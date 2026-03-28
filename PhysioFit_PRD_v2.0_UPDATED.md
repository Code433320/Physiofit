# PRODUCT REQUIREMENTS DOCUMENT (UPDATED)
## PhysioFit: AI-Powered Physiotherapy Gym Management Platform
### With QR Code Attendance, Auto-Extension, Scroll Animations & Discount System

**Version:** 2.0  
**Date:** February 2026  
**Status:** Enterprise Ready

---

## TABLE OF CONTENTS
1. Executive Summary
2. Product Overview
3. Core Features (Updated)
4. Technical Architecture
5. Security & Compliance
6. Implementation Roadmap
7. Key User Stories
8. Success Metrics
9. Appendix

---

## 1. EXECUTIVE SUMMARY

**PhysioFit 2.0** is a comprehensive, modern web-based membership management platform designed specifically for physiotherapy gym operations. The platform leverages advanced AI and Retrieval-Augmented Generation (RAG) technology to automate membership tracking, QR code-based attendance monitoring, intelligent membership extension, and personalized discount systems.

### Key Innovation: QR Code Attendance System

Instead of manual tracking, members receive **unique QR codes** that they scan upon arrival. The system automatically:
- Records attendance in real-time
- Deducts membership days
- Extends memberships for absent members (never waste days!)
- Updates AI recommendations based on attendance patterns
- Triggers notifications and special offers

### Key Objectives
- Automate attendance tracking via QR codes (zero manual work)
- Implement smart membership auto-extension (no lost days)
- Build modern, scrollable website with animations
- Provide first-time member discounts and loyalty rewards
- Enable AI-powered churn prediction and personalized retention
- Establish enterprise-grade security
- Create real-time admin dashboards

---

## 2. PRODUCT OVERVIEW

### 2.1 Problem Statement

Physiotherapy gym owners face critical challenges:
1. **Manual attendance tracking** - Time-consuming, error-prone
2. **Membership day loss** - Members forget to attend, lose prepaid days
3. **Outdated web presence** - No engaging member-facing website
4. **Limited discounting** - Can't attract first-time customers
5. **No incentives for regular attendance** - No rewards for loyalty
6. **Churn without insights** - Don't know who's at risk until it's too late

### 2.2 Solution: PhysioFit 2.0

A modern, intelligent platform that:
- **QR Code Attendance**: Members scan to check in (instant, accurate)
- **Auto-Extension Policy**: Unused days automatically extend membership (never waste prepaid time)
- **Modern Website**: Beautiful, animated landing page (converts visitors)
- **Smart Discounts**: First-time 20% off, loyalty rewards, seasonal offers
- **AI Intelligence**: Predicts churn, suggests personalized offers
- **Real-time Analytics**: Admins see live attendance and engagement

---

## 3. CORE FEATURES (UPDATED)

### 3.1 QR CODE ATTENDANCE SYSTEM ⭐ NEW

#### How It Works
```
Member arrives at gym
    ↓
Scans QR code with phone/tablet
    ↓
QR code links to check-in page (mobile-optimized)
    ↓
System verifies membership status
    ↓
IF ACTIVE:
  ├─ Deduct 1 day from membership
  ├─ Record attendance
  ├─ Update AI patterns
  └─ Show success message with days remaining
    
IF EXPIRED:
  ├─ Show renewal message
  ├─ Offer 15% renewal discount
  └─ Send push notification with renewal link
```

#### Technical Details
- **QR Code Format**: Unique URL with encrypted member token
- **Example**: `https://physiofit.com/check-in?token=abc123def456`
- **Mobile-First**: Fully responsive check-in page
- **Instant Updates**: Database updates within 100ms
- **Offline Support**: Queues check-ins if internet down, syncs when back online

#### Benefits
- ✅ Zero manual attendance tracking
- ✅ 100% accurate (no forgetting to mark attendance)
- ✅ Speed (members check in in <5 seconds)
- ✅ Data for AI insights
- ✅ Reduces admin workload by 80%

---

### 3.2 AUTOMATIC MEMBERSHIP EXTENSION ⭐ NEW

#### Philosophy
"Members should never lose prepaid days due to absence"

#### How It Works

**Scenario 1: Regular Attendee**
```
Member attends 3x per week for 30 days
Day 30 arrives
System detects: Member is active
Membership expires as normal
Member renews manually or gets reminder
```

**Scenario 2: Inconsistent Attendee (THE MAGIC)**
```
Member buys 30-day membership
Attends 5 days first week
Attends 0 days weeks 2-3 (vacation/illness)
Day 15 arrives with 0 check-ins in 7 days

SYSTEM AUTO-EXTENDS:
├─ Detects 7-day absence
├─ Automatically adds 7 days to membership
├─ Sends notification: "Your membership extended 7 days - no charge!"
├─ Encourages return with offer: "Welcome back! 20% off next renewal"
└─ Records in AI for pattern analysis

Member returns on day 20
Now has 22 days remaining (not 10)
Never feels cheated for missing days
```

#### Extension Rules
- **Trigger**: 7 consecutive days without attendance
- **Extension**: Automatically add 7 days
- **Limit**: Maximum 14 days extension per membership
- **Notification**: Instant push/email notification
- **Incentive**: Offer 15-20% off next renewal to encourage return

#### Benefits
- ✅ Increases perceived value
- ✅ Reduces churn (members feel cared for)
- ✅ Creates goodwill
- ✅ Brings inactive members back
- ✅ Data for AI to predict absent patterns

---

### 3.3 MODERN WEBSITE WITH SCROLL ANIMATIONS ⭐ NEW

#### Landing Page Features

**Hero Section (Above Fold)**
```
Background: Animated video of gym facility
Overlay: Semi-transparent gradient
Content:
  ├─ Headline: "Transform Your Health Journey"
  ├─ Subheading: "Expert physiotherapy with AI guidance"
  ├─ CTA Buttons: "Get Started" + "View Plans"
  └─ Animation: Fade-in from top on scroll
```

**How It Works Section**
```
4-step process with icons
Each card appears on scroll
Parallax effect on background
Animation: Slide from left/right on scroll
Icons animated when visible
```

**Membership Plans Section**
```
3 tier cards: Basic / Pro / Premium
Scroll to reveal pricing
Staggered card reveal animation
Hover: Scale up + shadow
Animation type: Fade + Scale on scroll
```

**Testimonials Section**
```
Member success stories
Image + quote + name
Carousel animation on scroll
Auto-rotate every 5 seconds
```

**FAQ Section**
```
Accordion with smooth open/close
Icons rotate on open
Answer slides down smoothly
Animation: Max-height transition
```

**CTA Section (Before Footer)**
```
Big action button
"Join Now - Get 20% Off"
Sticky position as user scrolls
Pulsing animation to draw attention
```

#### Scroll Animation Details

```javascript
// Intersection Observer for scroll animations
const observer = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      entry.target.classList.add('animate-in');
      // Options: slide-left, slide-right, fade-up, scale, zoom
    }
  });
});

// Animation types available:
- Fade in
- Slide from left
- Slide from right
- Slide from bottom
- Scale up
- Zoom in
- Rotate in
- Bounce in
- Stagger (for lists)
```

---

### 3.4 DISCOUNT & LOYALTY SYSTEM ⭐ NEW

#### First-Time Member Discount
- **Amount**: 20% off first month
- **Trigger**: New member account
- **Duration**: Valid for first 7 days
- **Conditions**: Valid with first membership purchase
- **Code**: AUTO_APPLIED (no code needed)
- **Example**: 30-day @ ₹3000 → ₹2400

#### Seasonal Discounts
- **New Year Special**: 30% off (Jan 1-31)
- **Summer Special**: 25% off (Jun 1-Aug 31)
- **Festival**: 20% off on Diwali week
- **Referral Bonus**: 15% off if referred by member

#### Loyalty Rewards Program
```
Tier 1: 0-3 months membership
├─ Earn: 1 point per day attended
└─ Redeem: 100 points = ₹500 discount

Tier 2: 3-12 months membership
├─ Earn: 1.5 points per day attended
├─ Bonus: 50 points on renewal
└─ Redeem: 80 points = ₹500 discount

Tier 3: 12+ months membership
├─ Earn: 2 points per day attended
├─ Bonus: 100 points on renewal
├─ VIP benefit: Free session/month
└─ Redeem: 60 points = ₹500 discount
```

#### Churn Prevention Discount
- **Trigger**: 7-day absence
- **Offer**: "We miss you! 25% off next renewal"
- **Additional**: Free consultation with trainer
- **Timing**: Sent on day 7 of absence (before auto-extension)

#### Referral Program
- **Invite**: Member invites friend
- **Friend signs up**: Inviter gets ₹500 credit
- **Friend buys membership**: Inviter gets 10% cashback

---

### 3.5 MEMBERSHIP MANAGEMENT (ENHANCED)

**Tiers Available**
- 7-day: Quick trial membership
- 30-day: Standard monthly
- 90-day: Quarterly (10% discount)
- 180-day: Half-year (20% discount)
- 365-day: Annual (30% discount)

**Features Per Tier**
- All tiers include: QR code check-in, AI assistance
- Pro: Priority slot booking, monthly trainer consultation
- Premium: Unlimited consultations, personal training, meal planning

**Membership Extensions**
- Manual: Member can extend before expiry (get 10% discount)
- Automatic: System extends for absence
- Auto-renewal: Optional recurring payment

---

### 3.6 CHECK-IN & ATTENDANCE (QR-BASED)

**Check-in Process**
1. Member scans QR code
2. Page loads (mobile optimized)
3. System validates membership
4. If active: Attendance recorded, days deducted
5. If expired: Renewal option shown
6. Confirmation screen with stats

**Check-in Page Features**
- Shows remaining days
- Shows last check-in time
- Motivational message based on streak
- Quick renewal button if expired
- Share stats on social media

**Attendance Tracking**
- Date/time of check-in
- Deduct 1 day per check-in
- Maximum 1 check-in per day
- Prevent duplicate check-ins (within 5 mins)
- Offline support (queue check-ins)

**Absence Tracking**
- Count consecutive days without check-in
- Trigger extension after 7 days
- Send reminder on day 5
- Offer discount on day 7

---

### 3.7 AI-POWERED FEATURES (ENHANCED)

**Attendance Pattern Analysis**
- Identify regular attendees
- Detect at-risk members (inconsistent)
- Predict likely to churn (using ML)
- Suggest optimal class times

**Personalized Recommendations**
- "You usually come Mondays - try our Monday special class!"
- "3-day absence detected - here's 20% off to bring you back"
- "Upgrade to Pro for priority booking"

**Churn Prediction**
- Score: 0-100% (likelihood to churn)
- Triggers: 7+ day absence, declining frequency, membership near expiry
- Action: Automatic discount offer

**Engagement Scoring**
- High: 20+ check-ins/month (reward with points)
- Medium: 10-19 check-ins/month (maintain)
- Low: <10 check-ins/month (send offers)

---

### 3.8 ADMIN DASHBOARD (REAL-TIME)

**Live Metrics**
- Today's attendance count
- Active members
- Expired memberships
- Members due for auto-extension
- Revenue today/month
- Churn risk members
- Automated QR generation by admin for daily attendance

**Attendance Analytics**
- Daily attendance graph
- Member activity heatmap
- Peak hours
- Least attended times
- Equipment usage patterns

**Member Management**
- Search members by ID/email
- View attendance history
- Manual extension capability
- Send targeted messages
- Bulk actions

**Discount Management**
- Create custom discounts
- Track discount usage
- See ROI per discount
- A/B test discount amounts

---

### 3.9 MEMBER PORTAL

**Dashboard**
- Remaining membership days (with countdown)
- Attendance streak (e.g., "7 days in a row!")
- Points/rewards balance
- Loyalty tier status

**Profile**
- Personal info
- Payment methods
- Membership history
- Download attendance certificate

**Check-in History**
- List of all check-ins
- Calendar view
- Monthly stats
- Export as PDF

**Notifications**
- Membership expiry reminders
- Rewards earned
- Special offers
- Auto-extension notification

---

## 4. TECHNICAL ARCHITECTURE

### Frontend Stack
- **Framework**: Next.js 14+ (server-side rendering)
- **UI**: React 18+, TypeScript
- **Styling**: Tailwind CSS
- **Animations**: Framer Motion, AOS (Animate On Scroll)
- **QR Scanning**: qr-scanner library (camera access)
- **Charts**: Recharts, Chart.js

### Backend Stack
- **API**: Express.js (Node.js), FastAPI (Python)
- **AI Service**: Anthropic Claude API, LangChain, RAG
- **Job Queue**: Bull (Redis) for async tasks
- **Notifications**: Twilio (SMS), SendGrid (Email), Firebase (Push)

### Database
- **PostgreSQL**: Members, memberships, attendance, transactions
- **Redis**: Session cache, rate limiting, real-time data
- **MongoDB**: Analytics, audit logs, AI predictions
- **Vector DB** (Pinecone/Weaviate): RAG embeddings

### Infrastructure
- **Hosting**: AWS (EC2, RDS, S3, Lambda)
- **Containerization**: Docker, Kubernetes
- **CDN**: CloudFront
- **CI/CD**: GitHub Actions

---

## 5. SECURITY & COMPLIANCE

### Data Protection
- GDPR, HIPAA, PCI DSS compliance
- AES-256 encryption at rest
- TLS 1.3 in transit
- Secure QR token (JWT encrypted)

### Authentication
- JWT tokens with RS256
- 2FA for admin accounts
- Biometric for member check-in (optional)
- OAuth 2.0 for social login

### QR Security
- Tokens expire after 24 hours
- Regenerate tokens monthly
- Log all QR scans
- Detect suspicious patterns

---

## 6. IMPLEMENTATION ROADMAP

### Phase 1: Foundation (Weeks 1-4)
- Database schema with attendance tracking
- User authentication
- Basic membership management
- PostgreSQL + Redis setup

### Phase 2: QR System (Weeks 5-7)
- QR code generation
- Check-in endpoint
- Mobile-friendly check-in page
- Attendance recording

### Phase 3: Core Features (Weeks 8-12)
- Auto-extension logic
- Discount system
- Admin dashboard
- Membership management

### Phase 4: Website (Weeks 13-16)
- Landing page with scroll animations
- Membership showcase
- FAQ section
- Testimonials carousel

### Phase 5: AI & Advanced (Weeks 17-20)
- RAG implementation
- Churn prediction model
- Personalized recommendations
- Analytics engine

### Phase 6: Polish & Deploy (Weeks 21-24)
- QA & testing
- Security audit
- Performance optimization
- Production deployment

**Total Timeline**: 24 weeks (6 months)

---

## 7. KEY USER STORIES

### Member Stories

**US-001: First-Time Visit**
```
As a new member,
I want to scan my QR code when I arrive,
So that I can check in instantly and start my workout.

Acceptance:
- Can scan QR from card or email
- Page loads in <2 seconds
- Shows "Welcome!" with remaining days
- No further steps needed
```

**US-002: Track Progress**
```
As a member,
I want to see my attendance streak and remaining days,
So that I stay motivated to attend regularly.

Acceptance:
- Dashboard shows: "15 days remaining, 7 day streak"
- Calendar shows check-in history
- Can see monthly stats
```

**US-003: Get Rewards**
```
As a loyal member,
I want to earn points for every check-in,
So that I can redeem them for discounts.

Acceptance:
- 1 point per day attended
- Can see points in dashboard
- Can apply points at renewal
```

**US-004: Membership Extended**
```
As an absent member,
I want my membership extended automatically,
So that I don't waste my prepaid days.

Acceptance:
- After 7 days no check-in, auto-extend 7 days
- Get notification of extension
- No extra charge
```

### Admin Stories

**US-005: Monitor Attendance**
```
As an admin,
I want to see live attendance numbers,
So that I know how many members are at the gym.

Acceptance:
- Dashboard shows: "32 members checked in today"
- Updates every 5 minutes
- Shows peak hours
```

**US-006: Identify At-Risk Members**
```
As an admin,
I want to see members at risk of churn,
So that I can send them targeted offers.

Acceptance:
- List sorted by churn probability
- Shows: "John Smith - 85% churn risk"
- Suggests: "Send him 25% renewal discount"
```

**US-007: Track Discounts**
```
As an admin,
I want to see which discounts work best,
So that I can optimize my marketing.

Acceptance:
- See: "20% off used by 45 people, ₹22,500 revenue"
- Can compare discount effectiveness
- See ROI per discount
```

---

## 8. SUCCESS METRICS & KPIs

### Business Metrics
- **Membership Renewal Rate**: Target 85% (from 60%)
- **Churn Reduction**: 20% YoY decrease
- **Payment Collection**: 95%+ on-time
- **Member Engagement**: 70%+ monthly active
- **NPS Score**: 50+

### Product Metrics
- **QR Check-in Rate**: 90%+ of members use QR
- **Auto-Extension Triggered**: 25%+ of memberships
- **Discount Redemption**: 40%+ of issued discounts
- **Website Conversion**: 8%+ (visitor to trial)
- **Average Session Time**: 3+ minutes

### Technical Metrics
- **Uptime**: 99.95% SLA
- **API Latency**: <200ms p95
- **Check-in Processing**: <100ms
- **Page Load**: <2 seconds
- **QR Scan to Confirmation**: <5 seconds

---

## 9. APPENDIX

### A. QR Code Format

```
Encoded Data: 
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "member_id": 12345,
  "valid_until": "2026-12-31"
}

Generated URL:
https://physiofit.com/check-in?token=abc123def456ghi789

QR Properties:
- Size: 400x400 pixels
- Format: PNG
- Error Correction: M (medium)
- Expiry: 12 months
- Regenerate: Monthly for security
```

### B. Auto-Extension Logic

```python
def check_auto_extension():
    # Run daily at 2 AM
    members = get_all_active_members()
    
    for member in members:
        last_checkin = member.last_attendance_date
        days_absent = (today - last_checkin).days
        
        if days_absent == 7:  # Exactly 7 days
            # Extend membership
            member.membership.days_remaining += 7
            member.membership.expiry_date += timedelta(days=7)
            
            # Log event
            log_extension(member.id, 7)
            
            # Send notification
            send_notification(member.email, 
                "Your membership has been extended 7 days!")
            
            # Create offer
            create_discount_offer(member.id, 
                code="WELCOME_BACK_20",
                discount=20,
                valid_days=30)
```

### C. Website Scroll Animation Examples

```jsx
// Hero section fade-in
<motion.div
  initial={{ opacity: 0 }}
  whileInView={{ opacity: 1 }}
  transition={{ duration: 0.8 }}
  viewport={{ once: true }}
>
  {/* Content */}
</motion.div>

// Card stagger animation
<motion.div
  initial={{ opacity: 0, y: 20 }}
  whileInView={{ opacity: 1, y: 0 }}
  transition={{ duration: 0.5, delay: index * 0.1 }}
  viewport={{ once: true }}
>
  {/* Card content */}
</motion.div>

// Parallax scroll
<motion.div
  style={{
    y: scrollY,
  }}
>
  {/* Background image */}
</motion.div>
```

### D. Discount Strategy

```
FIRST-TIME DISCOUNT
├─ 20% off first month
├─ Auto-applied
└─ Valid 7 days after signup

AUTO-EXTENSION OFFER
├─ Triggered on 7-day absence
├─ 25% off next renewal
├─ Valid 30 days
└─ Sent with extension notification

SEASONAL
├─ New Year: 30% off
├─ Festival: 20% off
├─ Anniversary: 15% off
└─ Referral: 15% off

LOYALTY
├─ 100 points = ₹500
├─ Double points on birthdays
└─ VIP rewards for 12+ month members
```

---

## 10. SUMMARY

**PhysioFit 2.0** transforms gym operations through:

✅ **QR Code Attendance** - Instant, accurate check-ins  
✅ **Auto-Extension** - Never waste prepaid days  
✅ **Modern Website** - Beautiful, animated landing page  
✅ **Smart Discounts** - Attract & retain members  
✅ **AI Intelligence** - Predict churn, personalize offers  
✅ **Real-time Analytics** - Know your business instantly  

**Result**: Higher revenue, happier members, zero manual work.

---

**Document Version:** 2.0  
**Last Updated:** February 2026  
**Status:** Production Ready  
**Next Review:** April 2026
