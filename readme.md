- ⚙️ Scalable Architecture (Celery + Redis)  
- 🌐 Dashboard UI  

---

## 🧠 Example (Dynamic Email Template)

```jinja2
Hello {{name}},

Hope you're doing well. I am {{from_name}} reaching out.

Your experience seems 
{% if feedback == "positive" %}
positive 😊
{% else %}
not so great 😅
{% endif %}

Would love to hear more from you.

{{from_signature}}
⚙️ Tech Stack
🐍 Backend: Django
⚡ Queue: Celery + Redis
🎨 Frontend: TailwindCSS
🧩 Templates: Jinja2 / Nunjucks
🗄️ Database: PostgreSQL
🛠️ Getting Started
1. Clone Repo
git clone https://github.com/your-username/surujflow.git
cd surujflow
2. Install Dependencies
pip install -r requirements.txt
3. Setup Environment Variables

Create .env file:

DEBUG=1
SECRET_KEY=
EMAIL_HOST=
EMAIL_HOST_USER=
EMAIL_HOST_PASSWORD=

POSTGRES_DATABASE=
POSTGRES_USER=
POSTGRES_PASSWORD=
POSTGRES_HOST=

REDIS_PROD_HOST=
FIELD_ENCRYPTION_KEY=
🔐 Generate Keys
python manage.py generate_encryption_key
from django.core.management.utils import get_random_secret_key
print(get_random_secret_key())
🗄️ Run Migrations
python manage.py migrate
▶️ Run Server
python manage.py runserver
⚙️ Run Worker
celery -A email_automation worker -l info -B --scheduler django_celery_beat.schedulers:DatabaseScheduler
🎨 Tailwind
python manage.py tailwind start
🔗 How It Works
⚠️ Important Notes
❌ Don’t use for spam
⚠️ Avoid Gmail/Yahoo for automation
✅ Use custom domain or SMTP providers
🔐 Secure credentials with .env
☁️ Deployment

Deploy easily on:

Railway
Render
DigitalOcean

👉 Requires:

Web service
Celery worker
📈 Why SurujFlow?

Because:

Manual outreach doesn’t scale
Time is your most valuable asset
Systems > Effort
🤝 Contributing

Contributions are welcome!
Fork it. Improve it. Scale it.

👤 Author

Suruj Kalita
Full Stack Developer | Automation Engineer | System Builder

⭐ Support

If you like this project:

👉 Star this repo
👉 Share with developers
👉 Build something powerful

🔥 Final Thought

Don’t work for your tools.
Build tools that work for you.


---


