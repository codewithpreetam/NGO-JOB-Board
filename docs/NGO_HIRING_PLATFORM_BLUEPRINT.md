# NGO Hiring Platform Blueprint

## Project Snapshot
- **Platform Name:** NGO Hiring
- **Primary Domain:** `ngohiring.org`
- **Audience:** Indian NGOs, social enterprises, foundations, and development sector organizations.
- **Hosting Target:** Hostinger (Horizon AI Builder-compatible deployment target).

---

## 1) Frontend UI Structure

### Design System
- **Style:** Modern, professional NGO-focused UI.
- **Color Palette:**
  - Primary: Deep Teal (`#0F766E` suggested)
  - Accent: Warm Amber (`#F59E0B` suggested)
  - Neutrals: Soft White (`#F8FAFC`) / Light Gray (`#E5E7EB`)
- **Typography:**
  - Headings: Plus Jakarta Sans
  - Body/UI: Inter
- **Visual Components:**
  - Card-based sections with rounded corners (`12px`) and soft shadows
  - High-contrast CTA buttons (primary and secondary variants)
  - Responsive spacing scale and mobile-first breakpoints

### Global UI Components
- Header + sticky nav
- Footer (links, contact, legal)
- Search bar with quick filters
- Listing cards (jobs/internships/etc.)
- Organization cards
- Stats counters
- Rich text renderer for blog/opportunity descriptions
- Pagination + filters + chips
- Toast/alert system
- Modal/dialog components

### Top Navigation
- Home
- Jobs
- Internships
- Fellowships
- Scholarships
- Grants
- Events
- News / Blog
- Post Opportunity
- Contact

### Homepage Sections
1. Hero section (search + quick filters + CTAs)
2. Featured jobs
3. Latest jobs
4. Featured organizations
5. Grants
6. Events
7. Internship & fellowship highlights
8. Platform statistics
9. Newsletter subscription

### Core User Interfaces
- Public discovery pages by opportunity type
- Opportunity detail page (SEO optimized)
- Authentication pages (login/signup + role selection)
- Job seeker dashboard
- Employer dashboard
- Admin dashboard
- Blog/news pages
- Contact page

---

## 2) Backend Architecture

### Recommended Stack (scalable and maintainable)
- **API Layer:** Node.js + NestJS (or Express with modular domains)
- **Database:** PostgreSQL
- **Cache/Queue:** Redis + BullMQ (emails, moderation queues, notifications)
- **File Storage:** S3-compatible object storage (for documents/logos/images)
- **Auth:** JWT + refresh tokens + OAuth (Google, optional LinkedIn)
- **Search:** PostgreSQL full-text initially; optional migration to OpenSearch/Meilisearch at scale

### Core Services (Domain Modules)
- `auth-service`
- `users-service`
- `organizations-service`
- `verification-service`
- `opportunities-service` (jobs, internships, fellowships, scholarships, grants, events)
- `applications-service`
- `blog-service`
- `admin-service`
- `notifications-service`
- `seo-service`
- `contact-service`
- `newsletter-service`

### API Design Principles
- RESTful versioned APIs: `/api/v1/...`
- Role-based middleware guards
- Input validation (zod/class-validator)
- Rate limiting on auth/posting endpoints
- Structured logging + request IDs
- Central error handling with safe responses

---

## 3) Database Schema (High-Level)

### `users`
- `id` (uuid, pk)
- `email` (unique)
- `password_hash`
- `role` (`admin`, `job_seeker`, `employer`)
- `is_active` (bool)
- `must_change_password` (bool, default true for seeded admin)
- `created_at`, `updated_at`

### `job_seeker_profiles`
- `id` (uuid, pk)
- `user_id` (fk -> users)
- `full_name`
- `phone`
- `preferred_locations` (jsonb)
- `skills` (jsonb)
- `education` (jsonb)
- `experience` (jsonb)
- `resume_url`
- `newsletter_subscribed` (bool)
- timestamps

### `organizations`
- `id` (uuid, pk)
- `name`
- `slug` (unique)
- `contact_email`
- `city`, `state`
- `website`
- `logo_url`
- `status` (`pending`, `approved`, `rejected`, `suspended`)
- `created_by_user_id` (fk -> users)
- `free_featured_credits` (int default 1)
- timestamps

### `organization_verification_docs`
- `id` (uuid, pk)
- `organization_id` (fk)
- `doc_type` (`aadhaar`, `pan`, `ngo_darpan`, `govt_id`)
- `file_url`
- `mime_type`
- `file_size_bytes` (<= max configured)
- `status` (`pending`, `approved`, `rejected`)
- `reviewed_by` (fk -> users nullable)
- `review_notes`
- timestamps

### `opportunities`
- `id` (uuid, pk)
- `type` (`job`, `internship`, `fellowship`, `scholarship`, `grant`, `event`)
- `organization_id` (fk)
- `title`
- `slug`
- `description_rich`
- `eligibility_criteria` (nullable)
- `location_city`, `location_state`, `is_remote`
- `salary_min_inr`, `salary_max_inr` (nullable)
- `job_type` (`full_time`, `part_time`, `contract`, `remote`, nullable for non-job)
- `cause_area` (`education`, `health`, `environment`, `gender`, `rural_development`, `livelihood`, `climate`, `other`)
- `experience_required` (nullable)
- `qualification_required` (nullable)
- `application_deadline`
- `how_to_apply`
- `contact_email`
- `image_or_logo_url`
- `is_featured` (bool)
- `status` (`pending`, `approved`, `rejected`, `archived`)
- `approved_by` (fk -> users nullable)
- `published_at` (nullable)
- timestamps

### `applications`
- `id` (uuid, pk)
- `opportunity_id` (fk)
- `job_seeker_user_id` (fk)
- `cover_letter` (nullable)
- `resume_url_snapshot`
- `status` (`applied`, `shortlisted`, `rejected`, `selected`)
- timestamps

### `saved_opportunities`
- `id` (uuid, pk)
- `user_id` (fk)
- `opportunity_id` (fk)
- timestamps

### `blog_posts`
- `id` (uuid, pk)
- `author_user_id` (fk)
- `organization_id` (fk nullable)
- `title`
- `slug` (unique)
- `content_rich`
- `image_url` (<= 1MB)
- `status` (`pending`, `approved`, `rejected`, `published`)
- `approved_by` (fk -> users nullable)
- `published_at` (nullable)
- timestamps

### `contact_submissions`
- `id` (uuid, pk)
- `name`
- `email`
- `subject`
- `message`
- `forwarded_to` (default `admin@ngohiring.org`)
- timestamps

### `newsletter_subscribers`
- `id` (uuid, pk)
- `email` (unique)
- `source`
- `is_active` (bool)
- timestamps

### `audit_logs`
- `id` (bigserial)
- `actor_user_id` (fk)
- `action`
- `entity_type`
- `entity_id`
- `meta` (jsonb)
- `created_at`

---

## 4) Role-Based Access Flow

### Roles
- **Admin**
  - Approves/rejects organizations, opportunities, blog posts
  - Features listings
  - Manages users and SEO settings
  - Views/downloads verification documents
- **Employer (Organization user)**
  - Registers organization + uploads docs
  - Can post opportunities only after org approval
  - Can submit blog posts (approval required)
- **Job Seeker**
  - Manages profile/resume
  - Saves/applies to opportunities
  - Tracks application status

### Guard Rules
- `/post-opportunity` requires authenticated employer + approved org
- Any pending/unapproved content is hidden from public pages
- Admin-only endpoints protected by role guards and strict audit logging

---

## 5) Admin Approval Workflow

### Employer / Organization Onboarding
1. Employer signs up and selects role = organization.
2. Creates organization profile or attaches to existing org (if available).
3. Uploads required docs (Aadhaar, PAN, NGO Darpan, Govt ID).
4. Admin reviews docs in verification queue.
5. Admin approves/rejects organization.
6. On approval: organization gets `free_featured_credits = 1`.

### Opportunity Publishing Workflow
1. Employer submits opportunity.
2. Status set to `pending`.
3. Admin reviews content and approves/rejects.
4. Approved opportunities become public and searchable.

### Blog Workflow
1. Admin or employer drafts blog.
2. Slug auto-generated from title.
3. Image validated (`<= 1MB`).
4. Admin approval required before publishing.

### Featured Job Rule
- If organization has `free_featured_credits > 0`, one listing can be featured and credit decremented.
- After credit exhausted, show message:
  - “To feature more jobs, please contact the admin.”
  - Include link to `/contact`.

---

## 6) SEO Structured Data Implementation

### Required SEO Foundations
- Dynamic meta title + description per page
- Open Graph + Twitter tags
- Canonical URLs
- Clean slugs (`/jobs/program-manager-delhi`)
- `sitemap.xml` (opportunities, blog, core pages)
- `robots.txt`
- Lazy loading + optimized media

### JobPosting JSON-LD (example)
```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "JobPosting",
  "title": "Program Manager",
  "description": "Lead education initiatives in rural districts.",
  "identifier": {
    "@type": "PropertyValue",
    "name": "NGO Hiring",
    "value": "JOB-12345"
  },
  "datePosted": "2026-01-10",
  "validThrough": "2026-02-15T23:59",
  "employmentType": "FULL_TIME",
  "hiringOrganization": {
    "@type": "Organization",
    "name": "ABC Foundation",
    "sameAs": "https://abcfoundation.org",
    "logo": "https://ngohiring.org/uploads/logo-abc.png"
  },
  "jobLocation": {
    "@type": "Place",
    "address": {
      "@type": "PostalAddress",
      "addressLocality": "New Delhi",
      "addressRegion": "Delhi",
      "addressCountry": "IN"
    }
  },
  "baseSalary": {
    "@type": "MonetaryAmount",
    "currency": "INR",
    "value": {
      "@type": "QuantitativeValue",
      "minValue": 600000,
      "maxValue": 900000,
      "unitText": "YEAR"
    }
  },
  "applicantLocationRequirements": {
    "@type": "Country",
    "name": "India"
  }
}
</script>
```

---

## 7) Page Routing Map

### Public Routes
- `/`
- `/jobs`
- `/internships`
- `/fellowships`
- `/scholarships`
- `/grants`
- `/events`
- `/blog`
- `/blog/:slug`
- `/opportunity/:type/:slug`
- `/organizations/:slug`
- `/contact`
- `/login`
- `/signup`

### Protected Routes (Job Seeker)
- `/dashboard/job-seeker`
- `/dashboard/job-seeker/profile`
- `/dashboard/job-seeker/applications`
- `/dashboard/job-seeker/saved`
- `/dashboard/job-seeker/alerts`

### Protected Routes (Employer)
- `/dashboard/employer`
- `/dashboard/employer/organization`
- `/dashboard/employer/opportunities`
- `/dashboard/employer/opportunities/new`
- `/dashboard/employer/blog/new`

### Protected Routes (Admin)
- `/dashboard/admin`
- `/dashboard/admin/users`
- `/dashboard/admin/organizations`
- `/dashboard/admin/verifications`
- `/dashboard/admin/opportunities`
- `/dashboard/admin/blog`
- `/dashboard/admin/seo`
- `/dashboard/admin/newsletter`
- `/dashboard/admin/contact-submissions`

---

## 8) Suggested Production Folder Structure

```text
ngo-hiring/
  apps/
    web/                         # Next.js frontend
      src/
        app/
        components/
        features/
        lib/
        styles/
    api/                         # NestJS backend
      src/
        modules/
          auth/
          users/
          organizations/
          opportunities/
          applications/
          blog/
          admin/
          newsletter/
          contact/
          seo/
        common/
        config/
  packages/
    ui/                          # shared design system
    types/                       # shared TS types
    config/                      # eslint/tsconfig/prettier shared
  infra/
    docker/
    nginx/
    terraform/                   # optional IaC
  docs/
    architecture/
    api/
  scripts/
    seed/
    migrate/
```

---

## 9) Scalable System Architecture (10,000+ Users)

### Runtime Topology
- CDN in front of frontend static assets
- Frontend app servers (auto-scaling)
- Backend API instances behind load balancer
- PostgreSQL managed instance with read replicas (if needed)
- Redis for caching and queue workloads
- Background workers for notifications, moderation, and digest emails
- Object storage + signed URLs for secure document access

### Performance Practices
- Server-side pagination and indexed filters
- DB indexing: `opportunities(type, status, published_at)`, `slug`, `application_deadline`
- Query caching for homepage/featured modules
- Image optimization + WebP/AVIF conversion
- Lazy load below-the-fold sections

### Security Practices
- RBAC and endpoint guards
- Password hashing with Argon2/bcrypt
- JWT rotation and revocation strategy
- MIME/type + size validation for uploads (`1MB` image limit)
- Virus scan pipeline for uploaded docs (recommended)
- Signed URLs with expiry for sensitive documents
- Audit trail for admin moderation actions

### Reliability & Ops
- Health checks (`/health`, `/ready`)
- Centralized logs + alerting
- Daily backups (DB + object metadata)
- Error monitoring (Sentry/OpenTelemetry)
- CI/CD with lint/test/build + migration gates

---

## Mandatory Business Rules Checklist
- Post Opportunity requires login and proper role checks.
- Organization must be admin-approved before posting.
- All opportunity types require admin approval before publish.
- Blog posts require admin approval before publish.
- Image upload max size = 1MB for blogs and opportunity media.
- Contact form submissions route to `admin@ngohiring.org`.
- New approved organization gets exactly one free featured listing credit.
- After free credit, show “Contact admin to feature jobs.” with Contact page link.
- Seed default admin user:
  - username/email alias: `admin`
  - temporary password: `ngohiring`
  - `must_change_password = true` on first login.

