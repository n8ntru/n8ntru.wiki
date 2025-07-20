This wiki is designed to help you master n8n—one of the most flexible workflow automation tools available. Here, you'll find everything from basic concepts to advanced use cases.

---

## 1. What is n8n? (In Simple Terms)

Imagine you have a set of digital LEGO bricks for your applications. **n8n** is exactly that. It lets you connect different services (like Gmail, Telegram, Trello, databases, and hundreds more) into a single chain, allowing them to perform routine tasks for you automatically.

Instead of writing code, you build a "workflow" in a visual editor by connecting blocks called "nodes."

> **By the way:** The name is pronounced **"n-eight-n,"** which sounds like "automation." The project was founded in Berlin in 2019.

---

## 2. The n8n Philosophy: Key Principles

n8n stands out from its alternatives thanks to a few core ideas:

* **Open & In Control.** n8n is open-source. You can install it on your own server (using Docker or Kubernetes) and be confident that your data never leaves your infrastructure. This is critical for security and compliance with GDPR and other data privacy laws.
* **Limitless Flexibility.** The platform offers 500+ pre-built integrations but doesn't limit you. If a node you need doesn't exist, you can write logic directly in a node using **JavaScript** or **Python**, or even build your own custom nodes to integrate with your internal systems.
* **A Fair Licensing Model.** The core product is free for internal use under the `Sustainable Use License`. You only pay if you build and sell a commercial service based on n8n. This makes powerful automation accessible to everyone.

---

## 3. Who is n8n for?

n8n is a universal tool that benefits a wide range of professionals.

### 👨‍💻 For Developers & IT Professionals
You get complete control and a powerful toolset:
- **Self-Hosting:** Deploy in Docker, Kubernetes, or even in air-gapped environments.
- **Customization:** Create your own nodes using Vue.js and TypeScript.
- **Security:** Integrate with HashiCorp Vault / AWS Secrets Manager for credential management and trust a SOC 2 Type II audited platform.
- **Versioning:** Store your workflows in Git and integrate them into your CI/CD pipelines.
- **Scalability:** Capable of processing massive data volumes (up to 220 workflow executions per second on a single instance).

### 📣 For Marketers, Bloggers & Small Business Owners
You can automate mundane tasks and free up time for creativity:
- **Content Management:** Automatically post to social media (Telegram, X/Twitter, etc.) from Notion, Google Sheets, or Airtable.
- **Content Generation:** Use built-in **AI nodes** to create post copy, email newsletters, and images with OpenAI/ChatGPT.
- **Lead Generation:** Automatically process form submissions (from Typeform, Tilda), enrich the data, and send it to a CRM (like HubSpot or Salesforce) with a notification in Slack or Telegram.
- **Email Marketing:** Create personalized email campaigns based on user actions.

### 🏢 For Large Organizations (Enterprise)
You get an enterprise-grade tool for secure and governed automation:
- **Role-Based Access Control (RBAC):** Configure roles and permissions for different teams and employees.
- **Single Sign-On (SSO):** Integrate with corporate authentication systems (SAML, OAuth2).
- **Audit & Monitoring:** Detailed logs to track all system activities.
- **Priority Support:** Direct access to the n8n team for resolving complex challenges.
- **Legacy System Integration:** Build custom nodes to interface with internal systems that lack a public API.

---

## 4. First Steps: How to Get Started

1.  **Choose Your Setup.**
    * **n8n Cloud:** The fastest way to start. Sign up on the [official website](https://n8n.io/), and you'll have a running environment in 2 minutes. Perfect for beginners and small businesses.
    * **Self-Hosted:** Full control. Requires basic Docker knowledge. Ideal for developers and companies focused on data security.

2.  **Create Your First Workflow.**
    * **Trigger:** The node that starts your automation (e.g., "Every 5 minutes" or "On new email").
    * **Node:** A block that performs an action (e.g., "Read data from Google Sheets," "Send a message to Telegram").
    * Connect them, activate the workflow, and watch the magic happen!

3.  **Explore Templates.**
    * n8n has hundreds of pre-built [templates](https://n8n.io/workflows/) for popular tasks. This is the best way to learn how workflows are constructed.

---

## 5. Popular Use Cases

* 🤖 **AI Assistants:** Build chatbots or AI agents that answer customer emails (Gmail + OpenAI), classify support tickets, and create tasks in Trello/Jira.
* 📈 **Marketing & Sales:** Fully sync leads from Typeform to your CRM, send welcome emails, and notify the sales team in Slack.
* 📦 **E-commerce:** Automatically update inventory in Shopify after an order, create shipping labels, and send SMS notifications to the customer.
* ⚙️ **IT & DevOps:** Monitor server health and automatically create incidents in PagerDuty or Jira when an alert is received from Prometheus.

---

## 6. Comparison with Alternatives (n8n vs. Make.com / Zapier)

| Criteria | n8n | Make.com / Zapier |
| :--- | :--- | :--- |
| **License** | Open-source (with limitations) | Proprietary SaaS |
| **Data Control** | Full (with self-hosting) | Data on vendor's servers |
| **Flexibility** | Maximum (custom code, custom nodes) | Limited to the UI |
| **Cost** | "Free-mium" (self-hosted) | Subscription-based on volume |
| **Complexity** | Medium (requires some technical skill) | Low (beginner-friendly) |

**Conclusion:** If you need maximum flexibility, data control, and aren't afraid of Docker, **n8n** is your choice. If you need dead-simple, out-of-the-box automation for less complex tasks, check out the alternatives.

---

## 7. Useful Links & Community

### Official Resources
* [Official Website](https://n8n.io/)
* [Full Documentation](https://docs.n8n.io/)
* [Blog for News and Use Cases](https://n8n.io/blog/)

### Learning & Examples
* [Workflow Templates](https://n8n.io/workflows/)
* [YouTube Channel](https://www.youtube.com/watch?v=w-Ve52OmYSQ&list=PL8QOepGJ9A3lv734lVtYb5J-Be7XKip7T5)

### Community
* [Community Forum](https://community.n8n.io/) - The best place to ask questions.
* [GitHub Repository](https://github.com/n8n-io/n8n) - Report bugs or suggest features here.
* [Discord Server](https://n8n.io/discord)