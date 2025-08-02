# Jermcee's Unraid Templates

This repository contains custom Docker container templates for use with Unraid's Community Applications plugin.

Each template is designed to simplify deployment of helpful and purpose-built containers for media servers, home automation, and more.

## 📦 Available Templates

| Template Name    | Description                                                                 |
|------------------|-----------------------------------------------------------------------------|
| Plex Notifier    | Notifies Plex users via email when new episodes are added to watched shows |
| ...              | *(Add more as you go)*                                                      |

> More coming soon. You can install any of these directly from this repo in Unraid's **Community Applications** tab.

## 🔧 How to Use

To add this template repo to Unraid:

1. Go to **Unraid → Docker → Add Container**
2. Click **Template Repositories** (at the bottom)
3. Add this URL: https://github.com/jjermany/unraid-templates
4. Click **Apply**, and all templates in this repo will appear in the Docker template dropdown.

## 📁 Template Structure

Each XML file inside the `templates/` folder defines a specific Docker container.

- `templates/plex-notifier.xml`  
- `templates/another-container.xml`

Each includes a minimal `<Overview>` tag for a friendly description in the Unraid UI.

## 🤝 Contributions

Feel free to fork and submit pull requests for additional Unraid templates or improvements.

---

Let me know if you'd like to add a license section, badge (e.g., MIT), or GitHub Actions build status. I can adjust based on whether you want to keep it minimal or lean more professional.
