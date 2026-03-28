# PHYSIOFIT 2.0 - COMPLETE IMPLEMENTATION GUIDE
## QR Attendance + Auto-Extension + Website Animations + Discounts

**This guide covers:**
- ✅ QR Code System
- ✅ Auto-Extension Logic
- ✅ Website Scroll Animations
- ✅ Discount Management
- ✅ Integration with existing system

---

## 🎯 PART 1: QR CODE ATTENDANCE SYSTEM

### 1.1 QR Code Generation

**Backend - Node.js/Express:**

```javascript
// qr-code.js
const QRCode = require('qrcode');
const jwt = require('jsonwebtoken');
const fs = require('fs');

// Generate secure QR code
async function generateMemberQR(memberId, email) {
  try {
    // Create encrypted token
    const token = jwt.sign(
      { 
        member_id: memberId,
        email: email,
        issued_at: new Date(),
        valid_until: new Date(Date.now() + 365 * 24 * 60 * 60 * 1000) // 1 year
      },
      process.env.QR_SECRET_KEY,
      { algorithm: 'HS256' }
    );

    // Create check-in URL
    const checkInUrl = `${process.env.WEBSITE_URL}/check-in?token=${token}`;

    // Generate QR code
    const qrCodePath = `public/qr-codes/${memberId}_${Date.now()}.png`;
    
    await QRCode.toFile(qrCodePath, checkInUrl, {
      errorCorrectionLevel: 'M',
      type: 'image/png',
      quality: 0.95,
      margin: 1,
      width: 400,
      color: {
        dark: '#1f7a3a',  // Green
        light: '#ffffff'
      }
    });

    return {
      success: true,
      qr_path: qrCodePath,
      token: token,
      check_in_url: checkInUrl
    };
  } catch (error) {
    console.error('QR generation failed:', error);
    return { success: false, error: error.message };
  }
}

module.exports = { generateMemberQR };
```

**Usage:**

```javascript
// routes/admin.js
const router = require('express').Router();
const { generateMemberQR } = require('../utils/qr-code');

// Generate QR for new member
router.post('/generate-qr/:member_id', async (req, res) => {
  const { member_id } = req.params;
  
  // Get member email from database
  const member = await Member.findById(member_id);
  
  const qrResult = await generateMemberQR(member_id, member.email);
  
  res.json(qrResult);
});

module.exports = router;
```

### 1.2 Check-in Endpoint

**Backend - Express:**

```javascript
// routes/attendance.js

/**
 * QR Check-in endpoint
 * Called when member scans QR code
 */
router.post('/api/attendance/check-in', async (req, res) => {
  const { token } = req.body;
  
  try {
    // 1. Verify and decode token
    let decoded;
    try {
      decoded = jwt.verify(token, process.env.QR_SECRET_KEY);
    } catch (err) {
      return res.json({ 
        success: false, 
        error: 'Invalid or expired QR code',
        code: 'INVALID_TOKEN'
      });
    }

    const { member_id } = decoded;

    // 2. Check for duplicate check-in (prevent multiple scans)
    const lastCheckIn = await pool.query(
      `SELECT check_in_time FROM attendance 
       WHERE member_id = $1 
       ORDER BY check_in_time DESC 
       LIMIT 1`,
      [member_id]
    );

    if (lastCheckIn.rows.length > 0) {
      const timeDiff = (new Date() - new Date(lastCheckIn.rows[0].check_in_time)) / 60000; // minutes
      
      if (timeDiff < 5) {
        return res.json({
          success: false,
          error: 'Already checked in within last 5 minutes',
          code: 'DUPLICATE_CHECK_IN'
        });
      }
    }

    // 3. Get member and active membership
    const memberResult = await pool.query(
      `SELECT m.id, u.name, u.email, m.phone_number,
              memb.id as membership_id,
              memb.days_remaining, 
              memb.expiry_date, 
              memb.status
       FROM members m
       JOIN users u ON m.user_id = u.id
       LEFT JOIN memberships memb ON m.id = memb.member_id 
         AND memb.status = 'ACTIVE'
       WHERE m.id = $1`,
      [member_id]
    );

    if (memberResult.rows.length === 0) {
      return res.json({ 
        success: false, 
        error: 'Member not found',
        code: 'MEMBER_NOT_FOUND'
      });
    }

    const member = memberResult.rows[0];

    // 4. Check if membership is active
    if (!member.days_remaining || member.days_remaining <= 0 || member.status !== 'ACTIVE') {
      return res.json({
        success: false,
        expired: true,
        error: 'Membership expired',
        member: {
          name: member.name,
          email: member.email,
          expiry_date: member.expiry_date
        },
        code: 'MEMBERSHIP_EXPIRED'
      });
    }

    // 5. Record check-in
    const checkInResult = await pool.query(
      `INSERT INTO attendance (member_id, check_in_time, days_deducted)
       VALUES ($1, NOW(), 1)
       RETURNING id, check_in_time`,
      [member_id]
    );

    // 6. Deduct 1 day from membership
    await pool.query(
      `UPDATE memberships 
       SET days_remaining = days_remaining - 1,
           last_activity = NOW()
       WHERE id = $1`,
      [member.membership_id]
    );

    // 7. Update last_checkin in members table (for extension logic)
    await pool.query(
      `UPDATE members SET last_checkin = NOW() WHERE id = $1`,
      [member_id]
    );

    // 8. Get updated days remaining
    const updatedMembership = await pool.query(
      `SELECT days_remaining FROM memberships WHERE id = $1`,
      [member.membership_id]
    );

    const daysRemaining = updatedMembership.rows[0].days_remaining;

    // 9. Send success response
    res.json({
      success: true,
      message: 'Check-in successful!',
      member: {
        id: member.id,
        name: member.name,
        email: member.email
      },
      attendance: {
        check_in_time: checkInResult.rows[0].check_in_time,
        days_deducted: 1,
        days_remaining: daysRemaining
      }
    });

    // 10. Async tasks (don't block response)
    // Send notification
    sendCheckInNotification(member.email, member.name, daysRemaining)
      .catch(err => console.error('Notification failed:', err));

    // Update AI
    updateAIMemberProfile(member_id)
      .catch(err => console.error('AI update failed:', err));

    // Check if should trigger renewal offer
    if (daysRemaining <= 5) {
      sendRenewalReminder(member_id)
        .catch(err => console.error('Renewal reminder failed:', err));
    }

  } catch (error) {
    console.error('Check-in error:', error);
    res.json({ 
      success: false, 
      error: 'Check-in failed',
      code: 'INTERNAL_ERROR'
    });
  }
});

module.exports = router;
```

### 1.3 Check-in Frontend Page (Mobile Optimized)

**Frontend - Next.js/React:**

```jsx
// pages/check-in.jsx
import { useState, useEffect } from 'react';
import { useRouter } from 'next/router';
import styles from '@/styles/CheckIn.module.css';

export default function CheckInPage() {
  const router = useRouter();
  const { token } = router.query;
  
  const [status, setStatus] = useState('loading');
  const [data, setData] = useState(null);
  const [error, setError] = useState(null);

  useEffect(() => {
    if (token) {
      processCheckIn();
    }
  }, [token]);

  const processCheckIn = async () => {
    try {
      setStatus('loading');
      
      const response = await fetch('/api/attendance/check-in', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ token })
      });

      const result = await response.json();

      if (result.success) {
        setStatus('success');
        setData(result);
        
        // Play success sound
        playSound('success');
        
        // Auto-redirect after 5 seconds
        setTimeout(() => {
          router.push('/member-dashboard');
        }, 5000);
      } else {
        setStatus('error');
        setData(result);
        setError(result.error);
      }
    } catch (err) {
      setStatus('error');
      setError('Network error. Please try again.');
    }
  };

  const playSound = (type) => {
    const audio = new Audio(`/sounds/${type}.mp3`);
    audio.play().catch(err => console.log('Sound play failed:', err));
  };

  if (status === 'loading') {
    return (
      <div className={styles.container}>
        <div className={styles.spinner}></div>
        <p>Processing check-in...</p>
      </div>
    );
  }

  if (status === 'success') {
    return (
      <div className={styles.containerSuccess}>
        <div className={styles.cardSuccess}>
          <div className={styles.checkmark}>✓</div>
          <h1>Check-in Successful!</h1>
          <p className={styles.welcome}>Welcome, {data.member.name}!</p>
          
          <div className={styles.stats}>
            <div className={styles.stat}>
              <span className={styles.label}>Days Remaining</span>
              <span className={styles.value}>{data.attendance.days_remaining}</span>
            </div>
            <div className={styles.stat}>
              <span className={styles.label}>Check-in Time</span>
              <span className={styles.value}>
                {new Date(data.attendance.check_in_time).toLocaleTimeString()}
              </span>
            </div>
          </div>

          {data.attendance.days_remaining <= 5 && (
            <div className={styles.alert}>
              <p>⚠️ Only {data.attendance.days_remaining} days left!</p>
              <button onClick={() => router.push('/renew')}>
                Renew Now
              </button>
            </div>
          )}

          <p className={styles.redirectText}>
            Redirecting in 5 seconds...
          </p>
        </div>
      </div>
    );
  }

  if (status === 'error') {
    return (
      <div className={styles.containerError}>
        <div className={styles.cardError}>
          <div className={styles.errorIcon}>✕</div>
          <h1>Check-in Failed</h1>
          <p>{error}</p>

          {data?.code === 'MEMBERSHIP_EXPIRED' && (
            <div className={styles.renewSection}>
              <p>Your membership expired on {data.member.expiry_date}</p>
              <button onClick={() => router.push('/renew')}>
                Renew Now - Get 15% Off!
              </button>
            </div>
          )}

          <button onClick={() => window.location.reload()}>
            Try Again
          </button>
        </div>
      </div>
    );
  }
}
```

**CSS Styling:**

```css
/* styles/CheckIn.module.css */

.container, .containerSuccess, .containerError {
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto;
}

.spinner {
  border: 4px solid rgba(255, 255, 255, 0.3);
  border-top: 4px solid white;
  border-radius: 50%;
  width: 50px;
  height: 50px;
  animation: spin 1s linear infinite;
}

@keyframes spin {
  to { transform: rotate(360deg); }
}

.cardSuccess {
  background: white;
  padding: 40px;
  border-radius: 20px;
  box-shadow: 0 20px 60px rgba(0,0,0,0.3);
  text-align: center;
  max-width: 400px;
  width: 90%;
}

.checkmark {
  font-size: 80px;
  color: #4CAF50;
  margin-bottom: 20px;
  animation: scaleIn 0.5s ease-out;
}

@keyframes scaleIn {
  0% { transform: scale(0); }
  100% { transform: scale(1); }
}

.stats {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 20px;
  margin: 30px 0;
  background: #f5f5f5;
  padding: 20px;
  border-radius: 10px;
}

.stat {
  display: flex;
  flex-direction: column;
}

.label {
  font-size: 12px;
  color: #666;
  text-transform: uppercase;
  margin-bottom: 5px;
}

.value {
  font-size: 28px;
  font-weight: bold;
  color: #1f7a3a;
}

.alert {
  background: #fff3cd;
  border-left: 4px solid #ff9800;
  padding: 15px;
  margin: 20px 0;
  border-radius: 5px;
}

.cardError {
  background: white;
  padding: 40px;
  border-radius: 20px;
  box-shadow: 0 20px 60px rgba(0,0,0,0.3);
  text-align: center;
  max-width: 400px;
  width: 90%;
}

.errorIcon {
  font-size: 80px;
  color: #f44336;
  margin-bottom: 20px;
}

button {
  background: #1f7a3a;
  color: white;
  border: none;
  padding: 15px 40px;
  border-radius: 10px;
  font-size: 16px;
  font-weight: bold;
  cursor: pointer;
  margin-top: 20px;
  transition: all 0.3s;
}

button:hover {
  background: #156b2f;
  transform: translateY(-2px);
}
```

---

## 🔄 PART 2: AUTO-EXTENSION LOGIC

### 2.1 Auto-Extension Cron Job

**Backend - Node.js:**

```javascript
// jobs/auto-extension.js
const cron = require('node-cron');
const pool = require('../db');
const { sendNotification } = require('../utils/notifications');
const { createDiscount } = require('../utils/discounts');

/**
 * Run daily at 2 AM to check for members needing auto-extension
 */
async function checkAutoExtensions() {
  console.log('Running auto-extension check...');

  try {
    // Get all active members
    const members = await pool.query(`
      SELECT m.id, u.name, u.email, m.last_checkin, memb.id as membership_id, memb.days_remaining
      FROM members m
      JOIN users u ON m.user_id = u.id
      JOIN memberships memb ON m.id = memb.member_id
      WHERE memb.status = 'ACTIVE'
    `);

    for (const member of members.rows) {
      // Calculate days since last check-in
      const lastCheckin = member.last_checkin ? new Date(member.last_checkin) : null;
      const daysSinceLastCheckin = lastCheckin 
        ? Math.floor((new Date() - lastCheckin) / (1000 * 60 * 60 * 24))
        : null;

      // If no check-in data, skip
      if (!daysSinceLastCheckin) continue;

      // Check if exactly 7 days since last check-in
      if (daysSinceLastCheckin === 7) {
        await extendMembership(member, 7);
      }
      
      // Send reminder on day 5
      if (daysSinceLastCheckin === 5) {
        await sendAbsenceReminder(member);
      }
    }

    console.log('Auto-extension check completed');
  } catch (error) {
    console.error('Auto-extension error:', error);
  }
}

/**
 * Extend membership for absent member
 */
async function extendMembership(member, daysToAdd) {
  try {
    // Update membership
    const updateResult = await pool.query(
      `UPDATE memberships 
       SET days_remaining = days_remaining + $1,
           expiry_date = expiry_date + INTERVAL '7 days',
           extension_count = COALESCE(extension_count, 0) + 1,
           last_extended = NOW()
       WHERE id = $2
       RETURNING days_remaining, expiry_date`,
      [daysToAdd, member.membership_id]
    );

    const updated = updateResult.rows[0];

    // Log extension
    await pool.query(
      `INSERT INTO membership_extensions (member_id, days_added, reason)
       VALUES ($1, $2, 'Auto-extension for absence')`,
      [member.id, daysToAdd]
    );

    // Send notification
    await sendNotification({
      member_email: member.email,
      member_name: member.name,
      type: 'extension',
      subject: 'Your Membership Has Been Extended!',
      message: `We miss you! We've automatically extended your membership by ${daysToAdd} days. Your new expiry date is ${updated.expiry_date}.`,
      data: {
        days_extended: daysToAdd,
        new_expiry: updated.expiry_date,
        days_remaining: updated.days_remaining
      }
    });

    // Create welcome back discount
    const discount = await createDiscount({
      member_id: member.id,
      discount_code: `WELCOME_BACK_${member.id}`,
      discount_percentage: 20,
      discount_type: 'renewal',
      valid_for_days: 30,
      max_uses: 1,
      reason: 'Auto-extension welcome back offer'
    });

    // Send discount notification
    await sendNotification({
      member_email: member.email,
      member_name: member.name,
      type: 'discount',
      subject: 'Special Offer: 20% Off Your Next Renewal!',
      message: `Welcome back! Use code ${discount.code} for 20% off your next membership renewal.`
    });

    console.log(`Extended membership for ${member.name} (${member.id})`);
  } catch (error) {
    console.error(`Extension failed for member ${member.id}:`, error);
  }
}

/**
 * Send reminder before auto-extension
 */
async function sendAbsenceReminder(member) {
  try {
    await sendNotification({
      member_email: member.email,
      member_name: member.name,
      type: 'reminder',
      subject: 'We Miss You! Come Back Soon',
      message: `You haven't visited us in 5 days. Don't miss out on your membership benefits! Visit us soon and get a special offer.`,
      data: {
        days_absent: 5,
        discount_offer: '25% off next visit'
      }
    });

    console.log(`Absence reminder sent to ${member.name}`);
  } catch (error) {
    console.error(`Reminder failed for member ${member.id}:`, error);
  }
}

/**
 * Schedule cron job
 * Runs every day at 2 AM
 */
cron.schedule('0 2 * * *', () => {
  checkAutoExtensions();
});

module.exports = { checkAutoExtensions };
```

### 2.2 Database Schema Update

```sql
-- Add extension tracking columns
ALTER TABLE memberships ADD COLUMN (
  extension_count INTEGER DEFAULT 0,
  last_extended TIMESTAMP,
  max_extensions INTEGER DEFAULT 2
);

-- Create extension log table
CREATE TABLE membership_extensions (
  id SERIAL PRIMARY KEY,
  member_id INTEGER REFERENCES members(id),
  days_added INTEGER NOT NULL,
  reason VARCHAR(255),
  created_at TIMESTAMP DEFAULT NOW()
);

-- Add last_checkin to members
ALTER TABLE members ADD COLUMN last_checkin TIMESTAMP;

-- Add index for auto-extension queries
CREATE INDEX idx_members_last_checkin ON members(last_checkin);
```

---

## ✨ PART 3: WEBSITE SCROLL ANIMATIONS

### 3.1 Setup Framer Motion

**Install:**
```bash
npm install framer-motion
npm install aos  # Alternate option
```

### 3.2 Scroll Animation Components

```jsx
// components/ScrollAnimations.jsx
import { motion } from 'framer-motion';
import { useInView } from 'react-intersection-observer';

/**
 * Fade-in on scroll
 */
export function FadeInOnScroll({ children, delay = 0 }) {
  const { ref, inView } = useInView({ threshold: 0.2 });

  return (
    <motion.div
      ref={ref}
      initial={{ opacity: 0 }}
      animate={inView ? { opacity: 1 } : { opacity: 0 }}
      transition={{ duration: 0.8, delay }}
    >
      {children}
    </motion.div>
  );
}

/**
 * Slide from left
 */
export function SlideFromLeft({ children, delay = 0 }) {
  const { ref, inView } = useInView({ threshold: 0.2 });

  return (
    <motion.div
      ref={ref}
      initial={{ opacity: 0, x: -50 }}
      animate={inView ? { opacity: 1, x: 0 } : { opacity: 0, x: -50 }}
      transition={{ duration: 0.8, delay }}
    >
      {children}
    </motion.div>
  );
}

/**
 * Slide from right
 */
export function SlideFromRight({ children, delay = 0 }) {
  const { ref, inView } = useInView({ threshold: 0.2 });

  return (
    <motion.div
      ref={ref}
      initial={{ opacity: 0, x: 50 }}
      animate={inView ? { opacity: 1, x: 0 } : { opacity: 0, x: 50 }}
      transition={{ duration: 0.8, delay }}
    >
      {children}
    </motion.div>
  );
}

/**
 * Scale up on scroll
 */
export function ScaleUp({ children, delay = 0 }) {
  const { ref, inView } = useInView({ threshold: 0.2 });

  return (
    <motion.div
      ref={ref}
      initial={{ opacity: 0, scale: 0.8 }}
      animate={inView ? { opacity: 1, scale: 1 } : { opacity: 0, scale: 0.8 }}
      transition={{ duration: 0.8, delay }}
    >
      {children}
    </motion.div>
  );
}

/**
 * Stagger children
 */
export function StaggerContainer({ children, delay = 0 }) {
  const { ref, inView } = useInView({ threshold: 0.2 });

  return (
    <motion.div
      ref={ref}
      initial="hidden"
      animate={inView ? "visible" : "hidden"}
      variants={{
        visible: {
          transition: {
            staggerChildren: 0.1,
            delayChildren: delay
          }
        }
      }}
    >
      {children}
    </motion.div>
  );
}

/**
 * Individual stagger item
 */
export function StaggerItem({ children }) {
  return (
    <motion.div
      variants={{
        hidden: { opacity: 0, y: 20 },
        visible: { opacity: 1, y: 0, transition: { duration: 0.5 } }
      }}
    >
      {children}
    </motion.div>
  );
}
```

### 3.3 Landing Page with Animations

```jsx
// pages/index.jsx
import { FadeInOnScroll, SlideFromLeft, SlideFromRight, ScaleUp, StaggerContainer, StaggerItem } from '@/components/ScrollAnimations';

export default function HomePage() {
  return (
    <div>
      {/* HERO SECTION */}
      <section className="hero">
        <FadeInOnScroll>
          <h1>Transform Your Health Journey</h1>
          <p>Expert physiotherapy with AI guidance</p>
          <button>Get Started</button>
        </FadeInOnScroll>
      </section>

      {/* HOW IT WORKS SECTION */}
      <section className="how-it-works">
        <FadeInOnScroll>
          <h2>How It Works</h2>
        </FadeInOnScroll>

        <StaggerContainer delay={0.2}>
          <StaggerItem>
            <Card icon="1️⃣" title="Scan QR Code" desc="Check in instantly" />
          </StaggerItem>
          <StaggerItem>
            <Card icon="2️⃣" title="Track Progress" desc="See your stats" />
          </StaggerItem>
          <StaggerItem>
            <Card icon="3️⃣" title="Get Offers" desc="Earn rewards" />
          </StaggerItem>
          <StaggerItem>
            <Card icon="4️⃣" title="Achieve Goals" desc="Transform your life" />
          </StaggerItem>
        </StaggerContainer>
      </section>

      {/* MEMBERSHIP PLANS SECTION */}
      <section className="plans">
        <FadeInOnScroll>
          <h2>Choose Your Plan</h2>
        </FadeInOnScroll>

        <div className="plans-grid">
          <SlideFromLeft delay={0}>
            <PlanCard name="Basic" price="₹999" features={['30 days', 'QR check-in', 'Basic AI']} />
          </SlideFromLeft>
          <ScaleUp delay={0.2}>
            <PlanCard name="Pro" price="₹1999" features={['90 days', 'Priority booking', 'Full AI']} popular />
          </ScaleUp>
          <SlideFromRight delay={0.4}>
            <PlanCard name="Premium" price="₹4999" features={['365 days', 'Personal trainer', 'VIP support']} />
          </SlideFromRight>
        </div>
      </section>

      {/* TESTIMONIALS SECTION */}
      <section className="testimonials">
        <FadeInOnScroll>
          <h2>Member Success Stories</h2>
        </FadeInOnScroll>

        <StaggerContainer delay={0.2}>
          {testimonials.map((testimonial, index) => (
            <StaggerItem key={index}>
              <Testimonial {...testimonial} />
            </StaggerItem>
          ))}
        </StaggerContainer>
      </section>

      {/* FEATURES SECTION */}
      <section className="features">
        <h2>Why Choose PhysioFit?</h2>
        
        <div className="features-grid">
          <SlideFromLeft delay={0}>
            <FeatureCard icon="📱" title="QR Check-in" desc="Instant attendance tracking" />
          </SlideFromLeft>
          <SlideFromLeft delay={0.1}>
            <FeatureCard icon="🎁" title="Auto-Extension" desc="Never waste prepaid days" />
          </SlideFromLeft>
          <SlideFromLeft delay={0.2}>
            <FeatureCard icon="🤖" title="AI Powered" desc="Personalized recommendations" />
          </SlideFromLeft>
          <SlideFromLeft delay={0.3}>
            <FeatureCard icon="💰" title="Great Discounts" desc="Save up to 30%" />
          </SlideFromLeft>
        </div>
      </section>

      {/* CTA SECTION */}
      <section className="cta-final">
        <ScaleUp>
          <h2>Ready to Transform?</h2>
          <p>Join 1000+ members today</p>
          <button className="cta-button">Get 20% Off First Month</button>
        </ScaleUp>
      </section>
    </div>
  );
}

function Card({ icon, title, desc }) {
  return (
    <div className="card">
      <div className="card-icon">{icon}</div>
      <h3>{title}</h3>
      <p>{desc}</p>
    </div>
  );
}

function PlanCard({ name, price, features, popular }) {
  return (
    <div className={`plan-card ${popular ? 'popular' : ''}`}>
      {popular && <span className="badge">Most Popular</span>}
      <h3>{name}</h3>
      <p className="price">{price}</p>
      <ul>
        {features.map((f, i) => <li key={i}>✓ {f}</li>)}
      </ul>
      <button>Choose Plan</button>
    </div>
  );
}

function Testimonial({ name, image, quote, role }) {
  return (
    <div className="testimonial">
      <img src={image} alt={name} />
      <p>"{quote}"</p>
      <p className="author">- {name}, {role}</p>
    </div>
  );
}

function FeatureCard({ icon, title, desc }) {
  return (
    <div className="feature-card">
      <div className="icon">{icon}</div>
      <h3>{title}</h3>
      <p>{desc}</p>
    </div>
  );
}
```

**CSS:**

```css
/* styles/animations.css */

.hero {
  min-height: 100vh;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  display: flex;
  align-items: center;
  justify-content: center;
  color: white;
  text-align: center;
  padding: 20px;
}

.hero h1 {
  font-size: 56px;
  font-weight: 900;
  margin-bottom: 20px;
}

.hero p {
  font-size: 24px;
  margin-bottom: 30px;
  opacity: 0.9;
}

.hero button {
  padding: 15px 40px;
  font-size: 18px;
  background: white;
  color: #667eea;
  border: none;
  border-radius: 50px;
  cursor: pointer;
  font-weight: bold;
  transition: all 0.3s;
}

.hero button:hover {
  transform: translateY(-3px);
  box-shadow: 0 10px 30px rgba(0,0,0,0.3);
}

/* Cards Grid */
.plans-grid, .features-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 30px;
  padding: 40px 20px;
}

.plan-card, .feature-card {
  background: white;
  border-radius: 15px;
  padding: 30px;
  box-shadow: 0 10px 30px rgba(0,0,0,0.1);
  transition: all 0.3s;
}

.plan-card:hover, .feature-card:hover {
  transform: translateY(-10px);
  box-shadow: 0 20px 50px rgba(0,0,0,0.2);
}

.plan-card.popular {
  border: 3px solid #667eea;
  transform: scale(1.05);
}

.badge {
  background: #667eea;
  color: white;
  padding: 5px 15px;
  border-radius: 20px;
  font-size: 12px;
  display: inline-block;
  margin-bottom: 10px;
}

/* Stagger animations */
@keyframes slideIn {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.cta-final {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  padding: 80px 20px;
  text-align: center;
}

.cta-button {
  padding: 18px 50px;
  font-size: 18px;
  background: #ffc107;
  color: #333;
  border: none;
  border-radius: 50px;
  cursor: pointer;
  font-weight: bold;
  margin-top: 30px;
  transition: all 0.3s;
}

.cta-button:hover {
  background: #ffb300;
  transform: scale(1.05);
}
```

---

## 💰 PART 4: DISCOUNT MANAGEMENT

### 4.1 Discount System

```javascript
// utils/discounts.js

async function createDiscount(params) {
  const {
    member_id,
    discount_code,
    discount_percentage,
    discount_type,
    valid_for_days,
    max_uses,
    reason
  } = params;

  const result = await pool.query(
    `INSERT INTO discounts (
      member_id,
      code,
      percentage,
      type,
      valid_until,
      max_uses,
      reason,
      created_at
    ) VALUES ($1, $2, $3, $4, NOW() + INTERVAL '${valid_for_days} days', $5, $6, NOW())
    RETURNING *`,
    [member_id, discount_code, discount_percentage, discount_type, max_uses, reason]
  );

  return result.rows[0];
}

async function applyDiscount(discount_code, membership_id) {
  // Get discount details
  const discount = await pool.query(
    `SELECT * FROM discounts WHERE code = $1 AND valid_until > NOW()`,
    [discount_code]
  );

  if (discount.rows.length === 0) {
    return { success: false, error: 'Invalid or expired discount code' };
  }

  const disc = discount.rows[0];

  // Check usage limit
  if (disc.times_used >= disc.max_uses) {
    return { success: false, error: 'Discount code limit exceeded' };
  }

  // Apply discount
  const membership = await pool.query(
    `SELECT price FROM memberships WHERE id = $1`,
    [membership_id]
  );

  const originalPrice = membership.rows[0].price;
  const discountAmount = (originalPrice * disc.percentage) / 100;
  const finalPrice = originalPrice - discountAmount;

  // Update membership price
  await pool.query(
    `UPDATE memberships SET price = $1, discount_applied = $2 WHERE id = $3`,
    [finalPrice, disc.id, membership_id]
  );

  // Increment usage
  await pool.query(
    `UPDATE discounts SET times_used = times_used + 1 WHERE id = $1`,
    [disc.id]
  );

  return {
    success: true,
    original_price: originalPrice,
    discount_amount: discountAmount,
    final_price: finalPrice,
    savings: `₹${discountAmount.toFixed(2)}`
  };
}

module.exports = { createDiscount, applyDiscount };
```

### 4.2 Database Schema

```sql
CREATE TABLE discounts (
  id SERIAL PRIMARY KEY,
  member_id INTEGER REFERENCES members(id),
  code VARCHAR(50) UNIQUE NOT NULL,
  percentage INTEGER NOT NULL,
  type VARCHAR(50),  -- 'first_time', 'auto_extension', 'seasonal', 'loyalty'
  valid_until TIMESTAMP NOT NULL,
  max_uses INTEGER DEFAULT 1,
  times_used INTEGER DEFAULT 0,
  reason TEXT,
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_discounts_code ON discounts(code);
CREATE INDEX idx_discounts_valid ON discounts(valid_until);
```

---

## 📊 Summary

**Complete Implementation covers:**

✅ QR Code generation & scanning  
✅ Check-in processing  
✅ Auto-extension logic  
✅ Website scroll animations  
✅ Discount system  
✅ Database schema  

All components integrate with your existing PhysioFit system!

---

**Version:** 1.0  
**Status:** Ready to Implement  
**Estimated Time:** 4-6 weeks
