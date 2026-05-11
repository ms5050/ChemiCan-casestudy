<div align="center">
  <img src="images/logo.png" alt="ChemiCan Logo" width="220"/>

  # 

  **Petroleum Device Services · Analytical Equipment · Scientific Consulting**

  [![Python](https://img.shields.io/badge/Python-3.8-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
  [![Django](https://img.shields.io/badge/Django-4.2-092E20?style=for-the-badge&logo=django&logoColor=white)](https://www.djangoproject.com/)
  [![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-336791?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
  [![Bootstrap](https://img.shields.io/badge/Bootstrap-5-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)](https://getbootstrap.com/)
  [![Railway](https://img.shields.io/badge/Deployed%20on-Railway-0B0D0E?style=for-the-badge&logo=railway&logoColor=white)](https://railway.app/)
  [![Live](https://img.shields.io/badge/Live%20Site-chemican.ca-00B37E?style=for-the-badge&logo=googlechrome&logoColor=white)](https://www.chemican.ca)

</div>

---

A full-stack, production-deployed B2B web platform built for **ChemiCan Inc.** — a Canadian company specializing in petroleum device services, precision analytical equipment sales, and technical consulting for the **oil & gas**, **pharmaceutical**, and **biomedical** industries.

> **⚠️ Confidentiality Notice**
> **Source code repository is private due to client confidentiality.**
> This document serves as a technical case study, showcasing architecture decisions, backend engineering, and UI/UX design methodology for portfolio purposes.

---

## Visual Showcase

### Hero Section — Dark Industrial Theme

![Hero Section](images/chemican.png)

*Full-width dark-themed hero with branded typography, a strong value proposition, and a responsive layout optimized for B2B conversion. The industrial color palette reinforces trust and authority with the energy sector audience.*

---

### Overview — Site Layout & Navigation

![Overview 1](images/chemican%201.png)

*Clean top navigation with branded dark header. Section hierarchy and typography guide the visitor through the value proposition without visual clutter.*

---

### Platform Sections — Feature Deep Dive

![Feature View 2](images/chemican%202.png)

![Feature View 3](images/chemican%203.png)

*Structured content sections presenting device services, trading communication networks, and analytical equipment offerings. Consistent card-based layout with icon-driven visual hierarchy.*

---

### Additional UI Views

![Additional View](images/chemican%204.png)

*Supplementary UI components and responsive layout elements demonstrating consistent dark-theme application across all page sections.*

---

### Services Page — Contracts & Consulting Offerings

![Services Page](images/chemican%20services.png)

*Dedicated services page presenting petroleum device calibration, analytical equipment maintenance contracts, and scientific consulting engagements. Clean grid layout with hover micro-interactions.*

---

### About Page

![About Page](images/chemican%20about.png)

*Company background, mission, and industry positioning. Designed to establish credibility and domain authority with the target B2B audience.*

---

### Contact & Inquiry Form

![Contact Form](images/chemican%20contact.png)

*Fully validated inquiry form with Google reCAPTCHA v2 integration. Submissions are persisted to PostgreSQL with a four-stage lifecycle tracker and trigger automated SMTP email notifications to the client's inbox.*

---

## Key Features & Technical Implementation

### 1. Professional Dark Mode UI

- Engineered a custom dark-theme layer on top of Bootstrap, replacing default light variables with an industrial color palette tailored for the energy sector.
- **Font Awesome** and **Ionicons** icon libraries integrated for semantic, scalable UI iconography across all pages.
- Responsive grid layout tested across all Bootstrap breakpoints (`xs` → `xl`), ensuring visual consistency on every device.
- Brand assets and background imagery served through Django's `collectstatic` pipeline, compiled into a single `staticfiles/` directory at build time to eliminate runtime file-system overhead.
- `django-widget-tweaks` used to inject Bootstrap CSS classes directly into Django form field widgets from within templates, keeping rendering logic clean and decoupled.

---

### 2. Dynamic Contact & Inquiry System

The contact system is built end-to-end with Django's form framework, providing data integrity, spam protection, and full auditability from submission to resolution.

**ModelForm with reCAPTCHA field injection:**
```python
# contact/forms.py
class ContactForm(forms.ModelForm):
    captcha = ReCaptchaField(widget=ReCaptchaV2Checkbox)

    class Meta:
        model = Contact
        fields = ['name', 'email', 'phone', 'description', 'captcha']
```

**Inquiry model with full lifecycle tracking:**
```python
# contact/models.py
CONTACT_STATUS_CHOICES = (
    ('new',         'New'),
    ('in_progress', 'In Progress'),
    ('completed',   'Completed'),
    ('closed',      'Closed'),
)

class Contact(models.Model):
    name        = models.CharField(max_length=50)
    email       = models.EmailField()
    phone       = models.CharField(max_length=15)
    description = models.TextField()
    date        = models.DateField(auto_now_add=True)
    status      = models.CharField(choices=CONTACT_STATUS_CHOICES, default='new')
```

**End-to-end flow:**
1. User submits the inquiry form — `ContactForm` runs server-side field validation.
2. reCAPTCHA token is verified against Google's API before the form is accepted.
3. On a valid submission, the `Contact` record is persisted to PostgreSQL.
4. Django's `send_mail` dispatches an automated notification to `support@chemican.ca` via Gmail SMTP with TLS encryption.
5. A success flash message is rendered and the user is redirected (Post/Redirect/Get pattern).
6. The client manages inquiry status transitions from the Django admin dashboard — no developer intervention required.

---

### 3. Security Architecture

| Layer | Implementation |
|---|---|
| Spam Prevention | Google reCAPTCHA v2 (Checkbox) via `django-recaptcha 3.0` |
| CSRF Protection | `CsrfViewMiddleware` enforced on all state-changing POST endpoints |
| Clickjacking | `XFrameOptionsMiddleware` with DENY policy |
| Trusted Origins | Explicit `CSRF_TRUSTED_ORIGINS` whitelist for all production domains |
| Secure Email | Gmail SMTP over TLS (port 587) |
| Custom Auth | `AbstractBaseUser` with email as the primary identifier |

---

### 4. Custom Authentication Architecture

Rather than Django's default username-based model, a fully custom `AbstractBaseUser` was implemented at project inception — the correct time to make this decision, as replacing the auth model post-migration is a breaking change in Django:

```python
# accounts/models.py
class CustomUser(AbstractBaseUser, PermissionsMixin):
    email     = models.EmailField(unique=True)
    fullname  = models.CharField(max_length=100)
    is_active = models.BooleanField(default=True)
    is_staff  = models.BooleanField(default=False)

    USERNAME_FIELD = 'email'
    REQUIRED_FIELDS = ['fullname']
```

A `CustomUserManager` handles both `create_user` and `create_superuser` flows, with email normalization and password hashing enforced at the manager level.

---

### 5. Sales & Equipment Catalog

- Django ORM-backed listings expose product name, description, quantity, and images through template context.
- A randomized upload path generator prevents filename collisions and obfuscates media storage structure:

```python
# sales/models.py
def upload_image_path(instance, filename):
    new_filename = random.randint(1, 99999999999999)
    name, ext = get_filename_ext(filename)
    return f"images/{new_filename}/{new_filename}{ext}"
```

- **Pillow** handles all image decoding and validation server-side.
- Full CRUD for product listings is delegated to the Django admin — zero custom UI required for client operations.

---

## System Architecture

```
chemican/
├── src/
│   ├── chemican/         # Project config, root URLs, WSGI/ASGI entry points, core views
│   ├── accounts/         # Custom AbstractBaseUser model & authentication logic
│   ├── contact/          # Inquiry ModelForm, reCAPTCHA, email dispatch, status tracking
│   ├── sales/            # Equipment catalog models, image upload, catalog views
│   ├── templates/        # HTML5 templates — index, services, contact, sales, about
│   └── static/           # CSS3, JavaScript, Bootstrap, FontAwesome, Ionicons, brand assets
├── staticfiles/          # Compiled static output (collectstatic target)
├── requirements.txt
├── .nixpacks.toml        # Railway Nixpacks build configuration
└── manage.py
```

---

## Tech Stack

<div align="center">

| Layer | Technology |
|---|---|
| **Language** | Python 3.8 |
| **Web Framework** | Django 4.2 |
| **Database** | PostgreSQL 16 |
| **Frontend** | HTML5, CSS3, JavaScript |
| **UI Framework** | Bootstrap (Dark Theme) |
| **Icon Libraries** | Font Awesome, Ionicons |
| **Forms** | Django ModelForms + django-widget-tweaks |
| **Spam Protection** | django-recaptcha (Google reCAPTCHA v2) |
| **Image Processing** | Pillow |
| **Email** | Django SMTP · Gmail · TLS |
| **WSGI Server** | Gunicorn |
| **Deployment Platform** | Railway (Nixpacks) |
| **Version Control** | Git / GitHub (Private) |

</div>

<br/>

![Python](https://img.shields.io/badge/Python-3.8-3776AB?style=flat-square&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-4.2-092E20?style=flat-square&logo=django&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-336791?style=flat-square&logo=postgresql&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5-7952B3?style=flat-square&logo=bootstrap&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Gunicorn](https://img.shields.io/badge/Gunicorn-WSGI-499848?style=flat-square&logo=gunicorn&logoColor=white)
![Railway](https://img.shields.io/badge/Deployed-Railway-0B0D0E?style=flat-square&logo=railway&logoColor=white)

---

## Deployment

The application is deployed to production on **Railway** using a Nixpacks declarative build pipeline:

| Step | Detail |
|---|---|
| **Build** | `python manage.py collectstatic --noinput` compiles all static assets |
| **Runtime** | Gunicorn WSGI server bound to Railway's dynamic `$PORT` |
| **Database** | PostgreSQL 16 provisioned as a Railway add-on, connected via `psycopg2-binary` |
| **Python** | Version pinned to `3.8`; native image libraries (`zlib`, `libjpeg`, `libpng`, `freetype`) installed at the Nix level to support Pillow |
| **Live URL** | [https://www.chemican.ca](https://www.chemican.ca) |

---

## About the Developer

This platform was independently designed, engineered, and deployed as a client engagement — from requirements gathering and database schema design through to production deployment and handoff.

> Available for full-stack Django projects, B2B web platforms, and technical consulting engagements.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mosayed-dev/)
[![Email](https://img.shields.io/badge/Email-Contact-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:mypc10080@gmail.com)

---

<div align="center">
  <sub>Engineered with precision for the energy & life sciences sector &nbsp;·&nbsp; © 2025 ChemiCan Inc.</sub>
</div>
