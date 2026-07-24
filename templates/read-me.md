# Dashboard Template

A lightweight, no-backend admin dashboard for managing tasks, projects, documents, and finances.

## Features

- **Task & Sprint Management** — Organize work into sprints with priorities and statuses
- **Work Log** — Track progress and completion metrics
- **Document Management** — Keep references and file paths organized
- **Finance Tracking** — Log receipts, categorize expenses, export tax summaries
- **Admin Access** — Secure access with code protection
- **Data Persistence** — All data stored locally in browser
- **Customizable** — Change colors, logo, and dashboard name easily

## Quick Start

1. Copy the HTML code below
2. Save it as `dashboard.html`
3. Open it in any web browser
4. Customize the CONFIG section (see below)
5. Deploy as a static file

## Customization

Before using, edit the CONFIG section to personalize:

```javascript
const CONFIG = {
  dashboardName: 'Dashboard',  // Your dashboard name
  logoUrl: 'https://your-logo-url.png',  // Your logo
  colors: {
    primary: '#7C5CFF',      // Purple
    secondary: '#0EA5E9',    // Blue
    error: '#E4163A',        // Red
    success: '#10B981',      // Green
  },
  companyName: 'My Company',  // For exports
};

const ADMIN_CODE = 'CHANGE_THIS';  // Set your access code
```

## Deployment Options

- **GitHub Pages** — Upload to a repo, enable Pages in settings
- **Vercel** — Drag & drop the file
- **Netlify** — Drag & drop or connect GitHub
- **Local** — Just open in browser

## Data Storage

- All data saved to browser `localStorage`
- Data persists across sessions
- No cloud sync (data stays local)
- To sync across devices, add a backend (Firebase, Supabase, etc.)

## Usage Tips

- **Inline task creation** — Click + under a sprint to add tasks directly
- **Drag sprints** — Reorder sprints by dragging the header
- **Confetti** — Complete a task for celebration
- **Edit titles** — Click page title or subtitle to edit
- **Dropdowns** — Click priority, goal, or status badges to change

## Tabs

**To-Do** — Create sprints and tasks with priorities, goals, and status tracking

**Work Log** — View sprint progress and completion rates

**Documents** — Store and reference important files and paths

**Finances** — Track expenses by category, view receipts, export summaries

## Customizing Colors

Edit CSS variables in the `<style>` section:

```css
:root {
  --accent-primary: #7C5CFF;
  --accent-blue: #0EA5E9;
  --error: #E4163A;
}
```

---

## Complete Code

Copy everything below and save as a `.html` file:

```html
<!DOCTYPE html>
<html lang="en">
<!--
  SETUP REQUIRED: Update the configuration section below before deploying
-->
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Dashboard</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
  <script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.9.0/dist/confetti.browser.min.js"></script>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    
    :root {
      --bg-primary: #FAFBFC;
      --bg-secondary: #EEF2F7;
      --bg-tertiary: #E5EAEE;
      --text-primary: #0F1419;
      --text-secondary: #525965;
      --text-tertiary: #7A828F;
      --border: #D4DADF;
      --accent-primary: #7C5CFF;
      --accent-secondary: #6D4FE8;
      --accent-light: #F0ECFF;
      --accent-blue: #0EA5E9;
      --accent-blue-light: #E0F2FE;
      --success: #31A24C;
      --warning: #F0AD4E;
      --error: #E4163A;
      --spacing-base: 8px;
      --gradient: linear-gradient(135deg, #7C5CFF 0%, #0EA5E9 100%);
      --gradient-subtle: linear-gradient(135deg, rgba(124, 92, 255, 0.1) 0%, rgba(14, 165, 233, 0.1) 100%);
      --shadow-sm: 0 2px 8px rgba(15, 20, 25, 0.06);
      --shadow-md: 0 4px 16px rgba(15, 20, 25, 0.1);
      --shadow-lg: 0 8px 24px rgba(15, 20, 25, 0.12);
    }
    
    html, body { 
      height: 100%; 
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', 'Helvetica Neue', sans-serif;
      background: linear-gradient(135deg, #FAFBFC 0%, #EEF2F7 100%);
      color: var(--text-primary); 
      line-height: 1.6;
      font-weight: 500;
    }
    
    button { cursor: pointer; font-family: inherit; }
    
    .layout { display: flex; height: 100vh; }
    
    .sidebar { 
      width: 240px; 
      background: rgba(255, 255, 255, 0.7);
      backdrop-filter: blur(20px);
      border-right: 1px solid rgba(212, 218, 223, 0.4);
      display: flex; 
      flex-direction: column; 
      height: 100vh; 
      position: relative;
      box-shadow: var(--shadow-sm);
      overflow-y: auto;
      position: sticky;
      top: 0;
    }
    
    .sidebar-top { 
      padding: calc(var(--spacing-base) * 3);
      flex: 1;
      display: flex;
      flex-direction: column;
    }
    
    .logo { 
      display: flex;
      align-items: center;
      justify-content: flex-start;
      margin-bottom: calc(var(--spacing-base) * 4);
      padding: 0 calc(var(--spacing-base) * 1.5);
      height: 50px;
    }
    
    .logo img {
      max-width: 100%;
      max-height: 50px;
      width: auto;
      height: auto;
      object-fit: contain;
    }
    
    .nav-section { margin-bottom: calc(var(--spacing-base) * 4); }
    
    .nav-label { 
      font-size: 11px;
      font-weight: 600;
      letter-spacing: 0.5px;
      text-transform: uppercase;
      color: var(--text-tertiary);
      margin-bottom: calc(var(--spacing-base) * 1.5);
      padding: 0 calc(var(--spacing-base) * 1.5);
    }
    
    .nav-item {
      display: flex;
      align-items: center;
      gap: calc(var(--spacing-base) * 1.5);
      height: 36px;
      padding: 0 calc(var(--spacing-base) * 1.5);
      border-radius: 8px;
      font-size: 13px;
      font-weight: 500;
      color: var(--text-secondary);
      border: none;
      background: none;
      width: 100%;
      text-align: left;
      transition: all 0.2s;
      cursor: pointer;
    }
    
    .nav-item:hover { background: var(--bg-secondary); color: var(--text-primary); }
    .nav-item.active { background: var(--accent-light); color: var(--accent-primary); }
    .nav-item i { width: 16px; text-align: center; }
    
    .main { flex: 1; overflow-y: auto; padding: calc(var(--spacing-base) * 4); background: var(--bg-secondary); }
    
    .page-header { 
      margin-bottom: calc(var(--spacing-base) * 4);
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      gap: calc(var(--spacing-base) * 2);
    }
    
    .page-header-left { flex: 1; }
    .page-header-actions { display: flex; gap: calc(var(--spacing-base) * 1); }
    
    .page-title {
      font-size: 32px;
      font-weight: 700;
      letter-spacing: -0.5px;
      margin-bottom: calc(var(--spacing-base) * 1);
      color: var(--text-primary);
      position: relative;
      width: fit-content;
      padding: 8px 12px;
      border-radius: 8px;
      cursor: pointer;
      transition: all 0.3s ease;
    }
    
    .page-title:hover { background: rgba(124, 92, 255, 0.1); }
    .page-title .edit-icon { opacity: 0; margin-left: 6px; font-size: 14px; color: var(--accent-primary); transition: opacity 0.2s; display: inline; }
    .page-title:hover .edit-icon { opacity: 1; }
    
    .page-subtitle {
      font-size: 14px;
      color: var(--text-secondary);
      position: relative;
      width: fit-content;
      padding: 8px 12px;
      border-radius: 8px;
      cursor: pointer;
      transition: all 0.3s ease;
      font-weight: 500;
    }
    
    .page-subtitle:hover { background: rgba(14, 165, 233, 0.1); }
    .page-subtitle .edit-icon { opacity: 0; margin-left: 6px; font-size: 12px; color: var(--accent-primary); transition: opacity 0.2s; display: inline; }
    .page-subtitle:hover .edit-icon { opacity: 1; }
    
    .page-title-input, .page-subtitle-input {
      padding: 6px 8px !important;
      border: 1px solid var(--accent-primary) !important;
      background: var(--bg-primary) !important;
      font-size: 13px;
      border-radius: 6px;
    }
    
    .page-title-input { font-size: 28px !important; font-weight: 700 !important; }
    .btn-new-header { padding: calc(var(--spacing-base) * 1.5) calc(var(--spacing-base) * 2) !important; font-size: 12px !important; height: fit-content; white-space: nowrap; }
    .btn-new-header i { font-size: 12px; }
    
    .content { display: none; }
    .content.active { display: block; }
    
    .login-container {
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      background: linear-gradient(135deg, #FAFBFC 0%, #EEF2F7 100%);
      display: flex;
      align-items: center;
      justify-content: center;
      z-index: 9999;
    }
    
    .login-container.hidden { display: none; }
    
    .login-box {
      background: rgba(250, 251, 252, 0.9);
      backdrop-filter: blur(20px);
      border: 1px solid rgba(212, 218, 223, 0.4);
      border-radius: 16px;
      padding: calc(var(--spacing-base) * 6);
      max-width: 420px;
      width: 90%;
      box-shadow: 0 20px 40px rgba(15, 20, 25, 0.15);
    }
    
    .login-logo { text-align: center; margin-bottom: calc(var(--spacing-base) * 4); }
    .login-logo img { max-width: 200px; height: auto; margin-bottom: calc(var(--spacing-base) * 2); }
    .login-title { font-size: 24px; font-weight: 700; text-align: center; color: var(--text-primary); margin-bottom: calc(var(--spacing-base) * 1); }
    .login-subtitle { font-size: 13px; text-align: center; color: var(--text-secondary); margin-bottom: calc(var(--spacing-base) * 4); }
    
    .login-form { display: flex; flex-direction: column; gap: calc(var(--spacing-base) * 2); }
    .login-form input { padding: calc(var(--spacing-base) * 2) calc(var(--spacing-base) * 2.5) !important; font-size: 14px !important; }
    .login-form .btn { margin-top: calc(var(--spacing-base) * 1); }
    
    .login-error {
      color: var(--error);
      font-size: 12px;
      text-align: center;
      display: none;
      margin-top: calc(var(--spacing-base) * 1);
      padding: calc(var(--spacing-base) * 1.5);
      background: rgba(228, 22, 58, 0.1);
      border-radius: 8px;
    }
    
    .login-error.show { display: block; }
    
    .logout-btn {
      margin-top: auto;
      margin-bottom: calc(var(--spacing-base) * 2);
      padding: calc(var(--spacing-base) * 1.5) calc(var(--spacing-base) * 2) !important;
      font-size: 12px !important;
      font-weight: 600;
      background: transparent !important;
      color: var(--error) !important;
      border: 2px solid var(--error) !important;
      border-radius: 8px;
      cursor: pointer;
      transition: all 0.2s;
      width: 100%;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: calc(var(--spacing-base) * 0.75);
    }
    
    .logout-btn:hover { background: rgba(228, 22, 58, 0.1) !important; }
    .hidden { display: none !important; }
    
    .card {
      background: rgba(255, 255, 255, 0.6);
      backdrop-filter: blur(16px);
      border: 1px solid rgba(212, 218, 223, 0.4);
      border-radius: 16px;
      padding: calc(var(--spacing-base) * 3);
      margin-bottom: calc(var(--spacing-base) * 3);
      box-shadow: var(--shadow-sm);
      transition: all 0.3s ease;
    }
    
    .card:hover { box-shadow: var(--shadow-md); border-color: rgba(124, 92, 255, 0.2); }
    
    .card-title {
      font-size: 15px;
      font-weight: 700;
      margin-bottom: calc(var(--spacing-base) * 2);
      display: flex;
      align-items: center;
      gap: calc(var(--spacing-base) * 1);
      background: var(--gradient-subtle);
      padding: calc(var(--spacing-base) * 1) calc(var(--spacing-base) * 1.5);
      border-radius: 8px;
    }
    
    .grid-2 { display: grid; grid-template-columns: 1fr 1fr; gap: calc(var(--spacing-base) * 2); }
    .form-group { display: flex; flex-direction: column; margin-bottom: calc(var(--spacing-base) * 3); }
    
    label {
      font-size: 12px;
      font-weight: 600;
      color: var(--text-primary);
      margin-bottom: calc(var(--spacing-base) * 1.5);
      text-transform: uppercase;
      letter-spacing: 0.3px;
    }
    
    input, select, textarea {
      padding: calc(var(--spacing-base) * 1.75) calc(var(--spacing-base) * 2.5);
      border: 1px solid rgba(212, 218, 223, 0.6);
      border-radius: 10px;
      font-size: 13px;
      font-family: inherit;
      background: rgba(255, 255, 255, 0.7);
      backdrop-filter: blur(8px);
      color: var(--text-primary);
      outline: none;
      transition: all 0.3s ease;
    }
    
    input:hover, select:hover, textarea:hover { border-color: rgba(124, 92, 255, 0.3); background: rgba(255, 255, 255, 0.8); }
    input:focus, select:focus, textarea:focus { border-color: var(--accent-primary); box-shadow: 0 0 0 3px rgba(124, 92, 255, 0.1); background: rgba(255, 255, 255, 0.9); }
    
    .btn {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: calc(var(--spacing-base) * 1);
      padding: calc(var(--spacing-base) * 2) calc(var(--spacing-base) * 3);
      background: var(--gradient);
      color: white;
      border: none;
      border-radius: 10px;
      font-size: 13px;
      font-weight: 600;
      cursor: pointer;
      transition: all 0.3s ease;
      width: 100%;
      box-shadow: 0 4px 12px rgba(124, 92, 255, 0.2);
    }
    
    .btn:hover { transform: translateY(-2px); box-shadow: 0 8px 20px rgba(124, 92, 255, 0.3); }
    .btn:active { transform: translateY(0); box-shadow: 0 2px 8px rgba(124, 92, 255, 0.2); }
    
    .btn-icon {
      width: auto;
      padding: calc(var(--spacing-base) * 1);
      border-radius: 6px;
      background: none;
      color: var(--text-secondary);
      border: none;
    }
    
    .btn-icon:hover { background: var(--bg-secondary); color: var(--text-primary); box-shadow: none; }
    
    .modal {
      display: none;
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      background: rgba(15, 20, 25, 0.5);
      backdrop-filter: blur(4px);
      z-index: 1000;
      align-items: center;
      justify-content: center;
    }
    
    .modal.open { display: flex; }
    
    .modal-content {
      background: rgba(250, 251, 252, 0.9);
      backdrop-filter: blur(20px);
      border: 1px solid rgba(212, 218, 223, 0.4);
      border-radius: 16px;
      padding: calc(var(--spacing-base) * 4);
      max-width: 500px;
      width: 90%;
      box-shadow: 0 20px 40px rgba(15, 20, 25, 0.15);
      position: relative;
    }
    
    .modal-title {
      font-size: 18px;
      font-weight: 700;
      margin-bottom: calc(var(--spacing-base) * 3);
      display: flex;
      align-items: center;
      gap: calc(var(--spacing-base) * 1);
      background: var(--gradient-subtle);
      padding: calc(var(--spacing-base) * 1.5);
      border-radius: 8px;
    }
    
    .modal-close {
      position: absolute;
      top: calc(var(--spacing-base) * 1.5);
      right: calc(var(--spacing-base) * 1.5);
      background: none;
      border: none;
      font-size: 20px;
      color: var(--text-secondary);
      cursor: pointer;
      padding: 0;
      width: 32px;
      height: 32px;
      display: flex;
      align-items: center;
      justify-content: center;
      border-radius: 6px;
      transition: all 0.2s;
    }
    
    .modal-close:hover { background: var(--bg-secondary); color: var(--text-primary); }
    
    .sprint-group {
      background: rgba(255, 255, 255, 0.5);
      backdrop-filter: blur(12px);
      border: 1px solid rgba(212, 218, 223, 0.4);
      border-radius: 14px;
      margin-bottom: calc(var(--spacing-base) * 3);
      overflow: visible;
      cursor: grab;
      transition: all 0.3s ease;
      box-shadow: var(--shadow-sm);
      position: relative;
    }
    
    .sprint-group:hover { box-shadow: var(--shadow-md); border-color: rgba(124, 92, 255, 0.2); }
    .sprint-group.dragging { opacity: 0.5; box-shadow: 0 12px 24px rgba(124, 92, 255, 0.25); }
    .sprint-group.drag-over { border-top: 3px solid var(--accent-primary); border-bottom: 3px solid var(--accent-primary); background: rgba(124, 92, 255, 0.05); }
    
    .sprint-header {
      padding: calc(var(--spacing-base) * 2.5) calc(var(--spacing-base) * 3);
      background: linear-gradient(135deg, rgba(124, 92, 255, 0.05), rgba(14, 165, 233, 0.05));
      border-bottom: 1px solid rgba(212, 218, 223, 0.3);
      display: flex;
      align-items: center;
      gap: calc(var(--spacing-base) * 2);
      cursor: pointer;
      user-select: none;
      transition: all 0.3s ease;
    }
    
    .sprint-header:hover { background: linear-gradient(135deg, rgba(124, 92, 255, 0.1), rgba(14, 165, 233, 0.1)); }
    
    .sprint-toggle {
      display: flex;
      align-items: center;
      justify-content: center;
      width: 20px;
      color: var(--text-secondary);
      font-size: 12px;
      transition: transform 0.2s;
    }
    
    .sprint-toggle.open { transform: rotate(90deg); }
    
    .sprint-name {
      font-size: 14px;
      font-weight: 600;
      color: var(--text-primary);
      position: relative;
      padding: 4px 8px;
      border-radius: 6px;
      display: flex;
      align-items: center;
      gap: calc(var(--spacing-base) * 0.5);
      min-height: 28px;
      flex-shrink: 0;
    }
    
    .sprint-name:hover { background: var(--bg-secondary); }
    .sprint-name-text { white-space: nowrap; }
    
    .sprint-name-edit {
      display: none;
      opacity: 0;
      color: var(--text-secondary);
      white-space: nowrap;
      transition: opacity 0.2s, color 0.2s;
      flex-shrink: 0;
      font-size: 12px;
      margin-left: 4px;
      cursor: pointer;
      padding: calc(var(--spacing-base) * 0.5) calc(var(--spacing-base) * 0.75);
      border-radius: 6px;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      background: none;
      border: none;
    }
    
    .sprint-name:hover .sprint-name-edit { display: inline-flex; opacity: 1; color: var(--text-secondary); }
    .sprint-name:hover .sprint-name-edit:hover { color: var(--accent-primary); background: rgba(124, 92, 255, 0.1); }
    
    .sprint-name-input { padding: 4px 8px !important; font-size: 14px; font-weight: 600; border: 1px solid var(--accent-primary) !important; background: var(--bg-primary) !important; border-radius: 6px; }
    
    .sprint-count { background: var(--accent-light); color: var(--accent-primary); padding: calc(var(--spacing-base) * 0.5) calc(var(--spacing-base) * 1.5); border-radius: 6px; font-size: 12px; font-weight: 600; margin-right: calc(var(--spacing-base) * 1); }
    
    .sprint-actions { display: flex; gap: calc(var(--spacing-base) * 0.5); opacity: 0; transition: opacity 0.2s; align-items: center; margin-left: auto; }
    .sprint-header:hover .sprint-actions { opacity: 1; }
    
    .sprint-action-btn {
      padding: calc(var(--spacing-base) * 0.5) calc(var(--spacing-base) * 0.75);
      font-size: 12px;
      color: var(--text-secondary);
      white-space: nowrap;
      flex-shrink: 0;
      border: none;
      background: none;
      cursor: pointer;
      transition: color 0.2s, background 0.2s;
      display: inline-flex;
      align-items: center;
      justify-content: center;
    }
    
    .sprint-action-btn:hover { color: var(--accent-primary); background: rgba(124, 92, 255, 0.1); border-radius: 6px; }
    
    .sprint-body { display: none; overflow: visible; position: relative; }
    .sprint-body.open { display: block; padding: calc(var(--spacing-base) * 2); overflow: visible; position: relative; }
    
    .sprint-table { width: 100%; border-collapse: collapse; margin-top: calc(var(--spacing-base) * 1); }
    .sprint-table thead { background: var(--bg-secondary); }
    
    .sprint-table th {
      padding: calc(var(--spacing-base) * 2) calc(var(--spacing-base) * 3);
      font-size: 11px;
      font-weight: 600;
      text-transform: uppercase;
      color: var(--text-tertiary);
      text-align: left;
      letter-spacing: 0.3px;
      border-bottom: 1px solid var(--border);
    }
    
    .sprint-table th:first-child { padding: calc(var(--spacing-base) * 2) calc(var(--spacing-base) * 1); text-align: center; }
    
    .sprint-table td {
      padding: calc(var(--spacing-base) * 2) calc(var(--spacing-base) * 3);
      font-size: 13px;
      color: var(--text-primary);
      border-bottom: 1px solid var(--border);
      position: relative;
      vertical-align: middle;
    }
    
    .sprint-table tbody tr:hover { background: var(--bg-secondary); }
    .sprint-table tbody tr:last-child td { border-bottom: none; }
    .task-name { font-weight: 500; }
    
    .sprint-table tbody td:first-child { padding: calc(var(--spacing-base) * 2) calc(var(--spacing-base) * 1); text-align: center; vertical-align: middle; }
    .sprint-table tbody td:first-child .task-checkbox { padding: 0; justify-content: center; margin: 0 auto; gap: 0; }
    
    .inline-task-row { border-top: 2px dashed rgba(124, 92, 255, 0.3); }
    
    .inline-task-input {
      width: 100%;
      padding: calc(var(--spacing-base) * 1.5) calc(var(--spacing-base) * 2) !important;
      font-size: 13px !important;
      background: rgba(124, 92, 255, 0.05) !important;
      border: 1px solid rgba(124, 92, 255, 0.3) !important;
      border-radius: 6px !important;
      font-weight: 500;
      outline: none;
      transition: all 0.2s;
    }
    
    .inline-task-input:focus { background: rgba(124, 92, 255, 0.1) !important; border-color: var(--accent-primary) !important; box-shadow: 0 0 0 3px rgba(124, 92, 255, 0.1) !important; }
    .inline-task-input::placeholder { color: var(--text-tertiary); }
    
    .task-checkbox { display: flex; align-items: center; gap: calc(var(--spacing-base) * 1); cursor: pointer; padding: calc(var(--spacing-base) * 0.75) calc(var(--spacing-base) * 1); border-radius: 6px; transition: all 0.3s ease; }
    .task-checkbox:hover { background: var(--accent-light); }
    
    .task-checkbox-box {
      width: 20px;
      height: 20px;
      border: 2px solid var(--accent-primary);
      border-radius: 6px;
      display: flex;
      align-items: center;
      justify-content: center;
      transition: all 0.3s ease;
      background: transparent;
    }
    
    .task-checkbox.completed .task-checkbox-box { background: var(--gradient); border-color: transparent; }
    .task-checkbox.completed .task-checkbox-box i { color: white; font-size: 12px; }
    
    .badge { display: inline-flex; align-items: center; padding: calc(var(--spacing-base) * 0.75) calc(var(--spacing-base) * 1.5); border-radius: 8px; font-size: 11px; font-weight: 700; backdrop-filter: blur(12px); }
    
    .priority-low { background: rgba(124, 92, 255, 0.15); color: var(--accent-primary); }
    .priority-medium { background: rgba(240, 173, 78, 0.15); color: #F57C00; }
    .priority-high { background: rgba(228, 22, 58, 0.15); color: #C62828; }
    
    .status-todo { background: rgba(124, 92, 255, 0.15); color: var(--accent-primary); }
    .status-progress { background: rgba(240, 173, 78, 0.15); color: #F57C00; }
    .status-review { background: rgba(14, 165, 233, 0.15); color: var(--accent-blue); }
    .status-done { background: rgba(49, 162, 76, 0.15); color: var(--success); }
    
    .unassigned-section {
      background: rgba(255, 255, 255, 0.5);
      backdrop-filter: blur(12px);
      border: 2px dashed rgba(212, 218, 223, 0.6);
      border-radius: 14px;
      padding: calc(var(--spacing-base) * 4);
      margin-top: calc(var(--spacing-base) * 4);
      box-shadow: var(--shadow-sm);
    }
    
    .unassigned-title {
      font-size: 14px;
      font-weight: 700;
      color: var(--text-primary);
      margin-bottom: calc(var(--spacing-base) * 3);
      display: flex;
      align-items: center;
      gap: calc(var(--spacing-base) * 1);
      background: var(--gradient-subtle);
      padding: calc(var(--spacing-base) * 1.5);
      border-radius: 8px;
    }
    
    .unassigned-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(240px, 1fr)); gap: calc(var(--spacing-base) * 2); }
    
    .task-card {
      background: rgba(255, 255, 255, 0.6);
      backdrop-filter: blur(12px);
      border: 1px solid rgba(212, 218, 223, 0.4);
      border-radius: 10px;
      padding: calc(var(--spacing-base) * 2.5);
      cursor: grab;
      transition: all 0.3s ease;
      box-shadow: var(--shadow-sm);
    }
    
    .task-card:hover { border-color: rgba(124, 92, 255, 0.3); box-shadow: var(--shadow-md); transform: translateY(-2px); }
    
    .progress-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: calc(var(--spacing-base) * 2); margin-bottom: calc(var(--spacing-base) * 3); }
    
    .progress-stat { background: var(--bg-primary); border: 1px solid var(--border); border-radius: 12px; padding: calc(var(--spacing-base) * 2.5); text-align: center; }
    .progress-value { font-size: 32px; font-weight: 700; color: var(--accent-primary); line-height: 1; margin-bottom: calc(var(--spacing-base) * 1); }
    .progress-label { font-size: 11px; font-weight: 600; text-transform: uppercase; color: var(--text-tertiary); letter-spacing: 0.3px; }
    
    .progress-bar-container { background: var(--bg-secondary); height: 8px; border-radius: 4px; overflow: hidden; margin-top: calc(var(--spacing-base) * 2); }
    .progress-bar { height: 100%; background: var(--gradient); transition: width 0.3s; }
    .progress-text { font-size: 12px; color: var(--text-secondary); margin-top: calc(var(--spacing-base) * 1); }
    
    .task-field { cursor: pointer; position: relative; padding: 4px 8px; border-radius: 4px; transition: all 0.2s; }
    .task-field:hover { background: var(--bg-secondary); }
    
    .task-dropdown {
      position: absolute;
      top: calc(100% + 2px);
      left: 0;
      background: var(--bg-primary);
      border: 1px solid var(--border);
      border-radius: 8px;
      box-shadow: 0 4px 12px rgba(0,0,0,0.15);
      z-index: 10000;
      min-width: 150px;
      margin-top: 0;
      pointer-events: auto;
    }
    
    .task-dropdown-item {
      display: block;
      width: 100%;
      padding: calc(var(--spacing-base)*1.5) calc(var(--spacing-base)*2);
      border: none;
      background: none;
      text-align: left;
      font-size: 13px;
      color: var(--text-primary);
      cursor: pointer;
      transition: all 0.2s;
    }
    
    .task-dropdown-item:hover { background: var(--bg-secondary); }
    
    .empty-state { padding: calc(var(--spacing-base) * 4) calc(var(--spacing-base) * 2); text-align: center; color: var(--text-tertiary); display: flex; flex-direction: column; align-items: center; gap: calc(var(--spacing-base) * 2); }
    .empty-state-icon { font-size: 32px; color: var(--accent-primary); opacity: 0.9; }
    .empty-state-text { font-size: 13px; line-height: 1.6; color: var(--text-secondary); }
    .empty-state-link { color: var(--accent-primary); text-decoration: underline; cursor: pointer; font-weight: 500; transition: all 0.2s; }
    .empty-state-link:hover { color: var(--accent-secondary); opacity: 0.8; }
  </style>
</head>
<body>
<!-- LOGIN -->
<div class="login-container" id="loginContainer">
  <div class="login-box">
    <div class="login-logo">
      <img src="" alt="Logo" id="headerLogo">
    </div>
    <div class="login-title">Admin Access</div>
    <div class="login-subtitle">Enter your access code to continue</div>
    <div class="login-form">
      <input type="password" id="passwordInput" placeholder="Access Code" onkeypress="if(event.key==='Enter') handleLogin()">
      <div class="login-error" id="loginError">Incorrect code. Please try again.</div>
      <button class="btn" onclick="handleLogin()"><i class="fas fa-lock"></i> Sign In</button>
    </div>
  </div>
</div>

<div class="layout" id="appLayout" style="display: none;">
  <div class="sidebar">
    <div class="sidebar-top">
      <div class="logo"><img src="" alt="Logo" id="sidebarLogo"></div>
      
      <div class="nav-section">
        <div class="nav-label">Work</div>
        <button class="nav-item active" onclick="switchTab('todo')"><i class="fas fa-tasks"></i> To-do</button>
        <button class="nav-item" onclick="switchTab('work')"><i class="fas fa-chart-line"></i> Work Log</button>
      </div>
      
      <div class="nav-section">
        <div class="nav-label">Ops</div>
        <button class="nav-item" onclick="switchTab('documents')"><i class="fas fa-file"></i> Documents</button>
        <button class="nav-item" onclick="switchTab('finances')"><i class="fas fa-wallet"></i> Finances</button>
      </div>
      
      <button class="logout-btn" onclick="handleLogout()"><i class="fas fa-sign-out-alt"></i> Sign Out</button>
    </div>
  </div>
  
  <div class="main">
    <!-- TO-DO -->
    <div id="todo" class="content active">
      <div class="page-header">
        <div class="page-header-left">
          <div class="page-title" onclick="editPageTitle(event)" onmousedown="event.stopPropagation();">To-do<span class="edit-icon"><i class="fas fa-pen"></i></span></div>
          <div class="page-subtitle" onclick="editPageSubtitle(event)" onmousedown="event.stopPropagation();">Organize work by sprint. Drag tasks from unassigned into groups.<span class="edit-icon"><i class="fas fa-pen"></i></span></div>
        </div>
        <div class="page-header-actions">
          <div style="position: relative; display: inline-block;">
            <button class="btn btn-new-header" onclick="toggleNewMenu()" title="Create Sprint or Task"><i class="fas fa-plus"></i> New</button>
            <div id="newMenu" style="display: none; position: absolute; top: 100%; right: 0; background: var(--bg-primary); border: 1px solid var(--border); border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.1); z-index: 100; margin-top: 4px; overflow: hidden; min-width: 150px;">
              <button style="width: 100%; padding: calc(var(--spacing-base)*2) calc(var(--spacing-base)*2.5); border: none; background: none; text-align: left; font-size: 13px; color: var(--text-primary); cursor: pointer; display: flex; align-items: center; gap: calc(var(--spacing-base)*1); transition: all 0.2s;" onmouseover="this.style.background='var(--bg-secondary)'" onmouseout="this.style.background='none'" onclick="openSprintModal(); toggleNewMenu();"><i class="fas fa-flag"></i> Sprint</button>
              <button style="width: 100%; padding: calc(var(--spacing-base)*2) calc(var(--spacing-base)*2.5); border: none; background: none; text-align: left; font-size: 13px; color: var(--text-primary); cursor: pointer; display: flex; align-items: center; gap: calc(var(--spacing-base)*1); transition: all 0.2s;" onmouseover="this.style.background='var(--bg-secondary)'" onmouseout="this.style.background='none'" onclick="openTaskModal(); toggleNewMenu();"><i class="fas fa-circle-plus"></i> Task</button>
            </div>
          </div>
        </div>
      </div>
      
      <div id="sprintGroups"></div>
      
      <div class="unassigned-section">
        <div class="unassigned-title"><i class="fas fa-layer-group"></i> Backlog</div>
        <div class="unassigned-grid" id="unassignedTasks"></div>
      </div>
    </div>
    
    <!-- WORK LOG -->
    <div id="work" class="content">
      <div class="page-header">
        <div class="page-title">Work Log</div>
        <div class="page-subtitle">Progress on your active sprint</div>
      </div>
      <div id="progressDash"></div>
    </div>
    
    <!-- DOCUMENTS -->
    <div id="documents" class="content">
      <div class="page-header">
        <div class="page-title">Documents</div>
        <div class="page-subtitle">Track business files and contracts</div>
      </div>
      <div class="card">
        <div class="card-title"><i class="fas fa-upload"></i> Add Document</div>
        <div class="grid-2">
          <div class="form-group"><label>Name</label><input type="text" id="docName" placeholder="Document name"></div>
          <div class="form-group"><label>Category</label><select id="docCategory"><option value="">Select category</option><option value="Legal">Legal & Trademark</option><option value="Business">Business</option><option value="Financial">Financial</option><option value="Product">Product</option><option value="Pitch">Pitch</option></select></div>
        </div>
        <div class="grid-2">
          <div class="form-group"><label>Path</label><input type="text" id="docPath" placeholder="/path/to/file"></div>
          <div class="form-group"><label>Date</label><input type="date" id="docDate"></div>
        </div>
        <button class="btn" onclick="addDocument()"><i class="fas fa-check"></i> Save</button>
      </div>
      <div class="card">
        <div class="card-title"><i class="fas fa-folder"></i> Documents</div>
        <div id="docsList"></div>
      </div>
    </div>
    
    <!-- FINANCES -->
    <div id="finances" class="content">
      <div class="page-header">
        <div class="page-title">Finances</div>
        <div class="page-subtitle">Receipts and tax deductions</div>
      </div>
      <div class="grid-2">
        <div class="card">
          <div class="card-title"><i class="fas fa-receipt"></i> Log Receipt</div>
          <div class="form-group"><label>Vendor</label><input type="text" id="recVendor" placeholder="Vendor name"></div>
          <div class="form-group"><label>Amount</label><input type="number" id="recAmount" placeholder="0.00" step="0.01"></div>
          <div class="form-group"><label>Category</label><select id="recCategory"><option value="">Select</option><option value="Software & Hosting">Software & Hosting</option><option value="Legal & Trademark">Legal</option><option value="Domain & Email">Domain</option><option value="Travel & Meals">Travel</option><option value="Equipment">Equipment</option><option value="Education">Education</option></select></div>
          <div class="form-group"><label>Paid With</label><select id="recPaymentType" onchange="togglePaymentCard()"><option value="">Select</option><option value="credit-card">Credit Card</option><option value="other">Other</option></select></div>
          <div class="form-group" id="creditCardGroup" style="display: none;"><label>Card</label><select id="recCreditCard"><option value="">Select card</option><option value="VISA">VISA</option><option value="Citi">Citi</option><option value="AMEX">AMEX</option><option value="Brex">Brex</option><option value="Mercury">Mercury</option><option value="Other">Other</option></select></div>
          <div class="form-group"><label>Date</label><input type="date" id="recDate"></div>
          <div class="form-group"><label>Image</label><input type="file" id="recImage" accept="image/*"></div>
          <div class="form-group"><label>Notes</label><textarea id="recNotes" placeholder="Notes" rows="2"></textarea></div>
          <button class="btn" onclick="addReceipt()"><i class="fas fa-check"></i> Log</button>
        </div>
        
        <div>
          <div class="card">
            <div class="card-title"><i class="fas fa-calculator"></i> Summary</div>
            <div style="font-size: 32px; font-weight: 700; color: var(--accent-primary); margin-bottom: calc(var(--spacing-base) * 1);" id="fin-total">$0.00</div>
            <div style="font-size: 11px; font-weight: 600; color: var(--text-tertiary); text-transform: uppercase; letter-spacing: 0.3px; margin-bottom: calc(var(--spacing-base) * 2);">Total Deductible</div>
            <button class="btn" onclick="exportFinances()"><i class="fas fa-download"></i> Export</button>
          </div>
          <div class="card">
            <div class="card-title"><i class="fas fa-chart-pie"></i> By Category</div>
            <div id="fin-bycat"></div>
          </div>
        </div>
      </div>
      <div class="card">
        <div class="card-title"><i class="fas fa-history"></i> History</div>
        <div id="recList"></div>
      </div>
    </div>
  </div>
</div>

<!-- MODALS -->
<div class="modal" id="sprintModal">
  <div class="modal-content">
    <button class="modal-close" onclick="closeSprintModal()"><i class="fas fa-times"></i></button>
    <div class="modal-title"><i class="fas fa-flag"></i> New Sprint</div>
    <div class="form-group"><label>Name</label><input type="text" id="sprintModalName" placeholder="Sprint name"></div>
    <div class="form-group"><label>Goal</label><input type="text" id="sprintModalGoal" placeholder="Goal (optional)"></div>
    <button class="btn" onclick="createSprint()" style="margin-top: calc(var(--spacing-base) * 1);"><i class="fas fa-check"></i> Create</button>
  </div>
</div>

<div class="modal" id="taskModal">
  <div class="modal-content">
    <button class="modal-close" onclick="closeTaskModal()"><i class="fas fa-times"></i></button>
    <div class="modal-title"><i class="fas fa-circle-plus"></i> New Task</div>
    <div class="form-group"><label>Task</label><input type="text" id="taskModalName" placeholder="Task name"></div>
    <div class="form-group"><label>Notes</label><textarea id="taskModalNotes" placeholder="Add task notes..." rows="3"></textarea></div>
    <div class="form-group"><label>Priority</label><select id="taskModalPriority"><option value="low">Low</option><option value="medium" selected>Medium</option><option value="high">High</option></select></div>
    <div class="form-group"><label>Goal</label><select id="taskModalGoal"><option value="">Select goal</option></select></div>
    <button class="btn" onclick="createTask()" style="margin-top: calc(var(--spacing-base) * 1);"><i class="fas fa-check"></i> Create</button>
  </div>
</div>

<script>
function load(key) { try { return JSON.parse(localStorage.getItem(key)) || []; } catch(e) { return []; } }
function save(key, data) { try { localStorage.setItem(key, JSON.stringify(data)); refresh(); } catch(e) { console.error(e); } }

const CONFIG = {
  dashboardName: 'Dashboard',
  logoUrl: 'https://cdn.jsdelivr.net/gh/YOUR_GITHUB_USERNAME/YOUR_REPO_NAME@main/logo.png',
  colors: { primary: '#7C5CFF', secondary: '#0EA5E9', error: '#E4163A', success: '#10B981' },
  companyName: 'My Company',
};

const ADMIN_CODE = 'CHANGE_THIS';

function handleLogin() {
  const code = document.getElementById('passwordInput').value;
  const errorEl = document.getElementById('loginError');
  if (code === ADMIN_CODE) {
    localStorage.setItem('saltos-admin-session', 'true');
    showDashboard();
    document.getElementById('passwordInput').value = '';
    errorEl.classList.remove('show');
  } else {
    errorEl.classList.add('show');
    document.getElementById('passwordInput').value = '';
  }
}

function handleLogout() {
  if (confirm('Are you sure you want to sign out?')) {
    localStorage.removeItem('saltos-admin-session');
    document.getElementById('loginContainer').classList.remove('hidden');
    document.getElementById('appLayout').style.display = 'none';
    document.getElementById('passwordInput').value = '';
    document.getElementById('loginError').classList.remove('show');
  }
}

function initializeDashboard() {
  const headerLogo = document.getElementById('headerLogo');
  const sidebarLogo = document.getElementById('sidebarLogo');
  if (headerLogo) headerLogo.src = CONFIG.logoUrl;
  if (sidebarLogo) sidebarLogo.src = CONFIG.logoUrl;
  document.title = CONFIG.dashboardName;
}

function showDashboard() {
  document.getElementById('loginContainer').classList.add('hidden');
  document.getElementById('appLayout').style.display = 'flex';
}

function checkAuthentication() {
  const isAuthenticated = localStorage.getItem('saltos-admin-session') === 'true';
  if (isAuthenticated) showDashboard();
  else {
    document.getElementById('loginContainer').classList.remove('hidden');
    document.getElementById('appLayout').style.display = 'none';
  }
}

function openSprintModal() { document.getElementById('sprintModal').classList.add('open'); }
function closeSprintModal() { document.getElementById('sprintModal').classList.remove('open'); }

function openTaskModal() {
  const epics = load('saltos-epics');
  const select = document.getElementById('taskModalGoal');
  select.innerHTML = '<option value="">Select goal</option>';
  epics.forEach(e => { select.innerHTML += '<option value="'+e.id+'">'+e.name+'</option>'; });
  document.getElementById('taskModal').classList.add('open');
}

function closeTaskModal() { document.getElementById('taskModal').classList.remove('open'); }

function createSprint() {
  const name = document.getElementById('sprintModalName').value.trim();
  if (!name) { alert('Name required'); return; }
  const sprints = load('saltos-sprints');
  sprints.push({id: Date.now(), name, goal: document.getElementById('sprintModalGoal').value.trim(), expanded: true, created: new Date().toISOString()});
  save('saltos-sprints', sprints);
  document.getElementById('sprintModalName').value = '';
  document.getElementById('sprintModalGoal').value = '';
  closeSprintModal();
}

function createTask(sprintId = '') {
  const name = document.getElementById('taskModalName').value.trim();
  if (!name) { alert('Name required'); return; }
  const notes = document.getElementById('taskModalNotes').value.trim();
  const priority = document.getElementById('taskModalPriority').value;
  const goalId = document.getElementById('taskModalGoal').value;
  const epics = load('saltos-epics');
  const epic = epics.find(e => e.id === parseInt(goalId));
  const tasks = load('saltos-tasks');
  const sid = sprintId || window.pendingSprintId || '';
  tasks.push({id: Date.now(), name, notes, priority, goalId: goalId ? parseInt(goalId) : '', goal: epic ? epic.name : '', sprint: sid, status: 'todo', created: new Date().toISOString()});
  save('saltos-tasks', tasks);
  document.getElementById('taskModalName').value = '';
  document.getElementById('taskModalNotes').value = '';
  document.getElementById('taskModalPriority').value = 'medium';
  document.getElementById('taskModalGoal').value = '';
  window.pendingSprintId = '';
  closeTaskModal();
}

function toggleNewMenu() {
  const menu = document.getElementById('newMenu');
  menu.style.display = menu.style.display === 'none' ? 'block' : 'none';
}

function editPageTitle(e) {
  const titleEl = e.currentTarget;
  const currentText = titleEl.textContent.replace(/\s*✎\s*/, '').trim();
  const input = document.createElement('input');
  input.className = 'page-title-input';
  input.type = 'text';
  input.value = currentText;
  input.style.width = '300px';
  const saveEdit = () => {
    const newText = input.value.trim() || 'To-do';
    titleEl.innerHTML = newText + '<span class="edit-icon"><i class="fas fa-pen"></i></span>';
  };
  input.onblur = saveEdit;
  input.onkeydown = (ev) => {
    if (ev.key === 'Enter') saveEdit();
    if (ev.key === 'Escape') titleEl.innerHTML = currentText + '<span class="edit-icon"><i class="fas fa-pen"></i></span>';
  };
  titleEl.innerHTML = '';
  titleEl.appendChild(input);
  input.focus();
  input.select();
}

function editPageSubtitle(e) {
  const subtitleEl = e.currentTarget;
  const currentText = subtitleEl.textContent.replace(/\s*✎\s*/, '').trim();
  const input = document.createElement('input');
  input.className = 'page-subtitle-input';
  input.type = 'text';
  input.value = currentText;
  input.style.width = '400px';
  const saveEdit = () => {
    const newText = input.value.trim() || 'Organize work by sprint. Drag tasks from unassigned into groups.';
    subtitleEl.innerHTML = newText + '<span class="edit-icon"><i class="fas fa-pen"></i></span>';
  };
  input.onblur = saveEdit;
  input.onkeydown = (ev) => {
    if (ev.key === 'Enter') saveEdit();
    if (ev.key === 'Escape') subtitleEl.innerHTML = currentText + '<span class="edit-icon"><i class="fas fa-pen"></i></span>';
  };
  subtitleEl.innerHTML = '';
  subtitleEl.appendChild(input);
  input.focus();
  input.select();
}

function toggleSprint(id) { const sprints = load('saltos-sprints'); const s = sprints.find(x => x.id === id); if (s) { s.expanded = !s.expanded; save('saltos-sprints', sprints); } }
function deleteSprint(id) { if (!confirm('Delete sprint? Tasks move to unassigned.')) return; let sprints = load('saltos-sprints'); sprints = sprints.filter(s => s.id !== id); const tasks = load('saltos-tasks'); tasks.forEach(t => { if (t.sprint === id) t.sprint = ''; }); save('saltos-sprints', sprints); save('saltos-tasks', tasks); }
function moveToSprint(taskId, sprintId) { const tasks = load('saltos-tasks'); const t = tasks.find(x => x.id === taskId); if (t) { t.sprint = sprintId; t.status = 'todo'; save('saltos-tasks', tasks); } }

function dragStart(e, taskId) { e.dataTransfer.effectAllowed = 'move'; e.dataTransfer.setData('taskId', taskId); e.stopPropagation(); }
function dragOver(e) { e.preventDefault(); e.dataTransfer.dropEffect = 'move'; }
function dropTaskToSprint(e, sprintId) { e.preventDefault(); e.stopPropagation(); const taskId = parseInt(e.dataTransfer.getData('taskId')); if (!isNaN(taskId)) moveToSprint(taskId, sprintId); }

function renderSprints() {
  const sprints = load('saltos-sprints');
  const tasks = load('saltos-tasks');
  const view = document.getElementById('sprintGroups');
  if (!sprints.length) { view.innerHTML = '<div class="card"><div class="empty-state"><div class="empty-state-icon"><i class="fas fa-flag"></i></div><div class="empty-state-text">No sprints yet. <span class="empty-state-link" onclick="openSprintModal();">Create one</span> to get started.</div></div></div>'; return; }
  let html = '';
  sprints.forEach((s, idx) => {
    const st = tasks.filter(t => t.sprint === ''+s.id);
    html += '<div class="sprint-group" draggable="true" ondragstart="dragSprintStart(event, '+idx+')" ondragover="dragSprintOver(event)" ondrop="dropSprint(event, '+idx+')" ondragleave="dragSprintLeave(event)">';
    html += '<div class="sprint-header" onclick="toggleSprint('+s.id+')">';
    html += '<span class="sprint-toggle '+(s.expanded?'open':'')+'>›</span>';
    html += '<span class="sprint-name" onmousedown="event.stopPropagation();"><span class="sprint-name-text">'+s.name+'</span><span class="sprint-name-edit" onclick="editSprintInline('+s.id+', event)"><i class="fas fa-pen"></i></span></span>';
    html += '<span class="sprint-count">'+st.length+'</span>';
    html += '<div class="sprint-actions"><button class="btn-icon sprint-action-btn" onclick="addTaskInlineSprint(\''+s.id+'\', event)" title="Add task"><i class="fas fa-plus"></i></button><button class="btn-icon sprint-action-btn" onclick="deleteSprint('+s.id+')" title="Delete"><i class="fas fa-trash"></i></button></div></div>';
    html += '<div class="sprint-body '+(s.expanded?'open':'')+ '" ondragover="dragOver(event)" ondrop="dropTaskToSprint(event, \''+s.id+'\')">';
    if (!st.length) { html += '<div class="empty-state"><div class="empty-state-icon"><i class="fas fa-inbox"></i></div><div class="empty-state-text">No tasks yet. Drag from unassigned or <span class="empty-state-link" onclick="addTaskInlineSprint(\''+s.id+'\', event); event.stopPropagation();">create a new task</span>.</div></div>'; }
    else {
      html += '<table class="sprint-table"><thead><tr><th style="width: 50px;"></th><th>Task</th><th>Priority</th><th>Goal</th><th>Status</th></tr></thead><tbody>';
      st.forEach(t => {
        const sn = {todo: 'To Do', progress: 'In Progress', review: 'In Review', done: 'Done'}[t.status];
        const notes = t.notes ? ' <span style="font-size: 11px; color: var(--text-tertiary);">'+t.notes.substring(0, 50)+'...</span>' : '';
        html += '<tr><td style="width: 50px; padding: 0; text-align: center;"><div class="task-checkbox '+(t.status==='done'?'completed':'')+ '" onclick="toggleTaskComplete('+t.id+', event)" style="margin: 0;"><div class="task-checkbox-box">'+(t.status==='done'?'<i class="fas fa-check"></i>':'')+' </div></div></td><td class="task-name">'+t.name+notes+'</td><td><span class="task-field badge priority-'+t.priority+'" onclick="showPriorityDropdown(event, '+t.id+')">' +t.priority+'</span></td><td><span class="task-field" onclick="showGoalDropdown(event, '+t.id+') " style="'+(t.goal?'color: var(--text-primary);':'color: var(--text-tertiary);')+'">'+( t.goal || 'No goal' )+'</span></td><td><span class="task-field badge status-'+t.status+'" onclick="showStatusDropdown(event, '+t.id+')">' +sn+'</span></td></tr>';
      });
      html += '<tr id="inline-task-row-'+s.id+'" class="inline-task-row" style="display: none;"><td style="padding: 0;"></td><td style="padding: calc(var(--spacing-base) * 2);"><input type="text" id="inline-task-input-'+s.id+'" class="inline-task-input" placeholder="Add a task..." onkeydown="handleInlineTaskKey(event, \''+s.id+'\')" onblur="cancelInlineTask(\''+s.id+'\')"></td><td></td><td></td><td></td></tr>';
      html += '</tbody></table>';
    }
    html += '</div></div>';
  });
  view.innerHTML = html;
}

function showPriorityDropdown(e, taskId) {
  e.stopPropagation();
  closeAllDropdowns();
  const tasks = load('saltos-tasks');
  const task = tasks.find(t => t.id === taskId);
  if (!task) return;
  const div = document.createElement('div');
  div.className = 'task-dropdown';
  div.id = 'dropdown-' + taskId;
  ['low', 'medium', 'high'].forEach(p => {
    const btn = document.createElement('button');
    btn.className = 'task-dropdown-item';
    btn.textContent = p.charAt(0).toUpperCase() + p.slice(1);
    btn.onclick = () => { task.priority = p; save('saltos-tasks', tasks); renderSprints(); };
    div.appendChild(btn);
  });
  e.currentTarget.appendChild(div);
  div.style.display = 'block';
}

function showGoalDropdown(e, taskId) {
  e.stopPropagation();
  closeAllDropdowns();
  const tasks = load('saltos-tasks');
  const epics = load('saltos-epics');
  const task = tasks.find(t => t.id === taskId);
  if (!task) return;
  const div = document.createElement('div');
  div.className = 'task-dropdown';
  div.id = 'dropdown-' + taskId;
  const noneBtn = document.createElement('button');
  noneBtn.className = 'task-dropdown-item';
  noneBtn.textContent = 'No goal';
  noneBtn.onclick = () => { task.goal = ''; task.goalId = ''; save('saltos-tasks', tasks); renderSprints(); };
  div.appendChild(noneBtn);
  epics.forEach(e => {
    const btn = document.createElement('button');
    btn.className = 'task-dropdown-item';
    btn.textContent = e.name;
    btn.onclick = () => { task.goal = e.name; task.goalId = e.id; save('saltos-tasks', tasks); renderSprints(); };
    div.appendChild(btn);
  });
  e.currentTarget.appendChild(div);
  div.style.display = 'block';
}

function showStatusDropdown(e, taskId) {
  e.stopPropagation();
  closeAllDropdowns();
  const tasks = load('saltos-tasks');
  const task = tasks.find(t => t.id === taskId);
  if (!task) return;
  const div = document.createElement('div');
  div.className = 'task-dropdown';
  div.id = 'dropdown-' + taskId;
  const statuses = ['todo', 'progress', 'review', 'done'];
  const labels = {todo: 'To Do', progress: 'In Progress', review: 'In Review', done: 'Done'};
  statuses.forEach(s => {
    const btn = document.createElement('button');
    btn.className = 'task-dropdown-item';
    btn.textContent = labels[s];
    btn.onclick = () => { task.status = s; save('saltos-tasks', tasks); renderSprints(); };
    div.appendChild(btn);
  });
  e.currentTarget.appendChild(div);
  div.style.display = 'block';
}

function closeAllDropdowns() { document.querySelectorAll('.task-dropdown').forEach(d => d.remove()); }

function toggleTaskComplete(taskId, event) {
  event.stopPropagation();
  const tasks = load('saltos-tasks');
  const task = tasks.find(t => t.id === taskId);
  if (!task) return;
  const wasCompleted = task.status === 'done';
  task.status = wasCompleted ? 'todo' : 'done';
  save('saltos-tasks', tasks);
  if (task.status === 'done') { confetti({particleCount: 100, spread: 70, origin: { y: 0.6 }}); }
  renderSprints();
}

function dragSprintStart(e, idx) { e.dataTransfer.effectAllowed = 'move'; e.dataTransfer.setData('sprintIdx', idx); e.target.classList.add('dragging'); }
function dragSprintOver(e) { e.preventDefault(); e.dataTransfer.dropEffect = 'move'; e.currentTarget.classList.add('drag-over'); }
function dragSprintLeave(e) { e.currentTarget.classList.remove('drag-over'); }

function dropSprint(e, targetIdx) {
  e.preventDefault();
  e.currentTarget.classList.remove('drag-over');
  const sourceIdx = parseInt(e.dataTransfer.getData('sprintIdx'));
  if (isNaN(sourceIdx)) return;
  const sprints = load('saltos-sprints');
  if (sourceIdx === targetIdx) return;
  const [movedSprint] = sprints.splice(sourceIdx, 1);
  sprints.splice(targetIdx, 0, movedSprint);
  document.querySelectorAll('.sprint-group').forEach(el => el.classList.remove('dragging'));
  save('saltos-sprints', sprints);
}

function editSprintInline(sprintId, e) {
  e.stopPropagation();
  const sprints = load('saltos-sprints');
  const sprint = sprints.find(s => s.id === sprintId);
  if (!sprint) return;
  const nameEl = e.currentTarget.parentElement;
  const oldName = sprint.name;
  const input = document.createElement('input');
  input.className = 'sprint-name-input';
  input.type = 'text';
  input.value = oldName;
  input.style.width = '200px';
  const saveEdit = () => {
    const newName = input.value.trim();
    if (newName && newName !== oldName) { sprint.name = newName; save('saltos-sprints', sprints); }
  };
  input.onblur = saveEdit;
  input.onkeydown = (ev) => {
    if (ev.key === 'Enter') saveEdit();
    if (ev.key === 'Escape') renderSprints();
  };
  nameEl.innerHTML = '';
  nameEl.appendChild(input);
  input.focus();
  input.select();
}

function addTaskInlineSprint(sprintId, event) {
  event.stopPropagation();
  const row = document.getElementById('inline-task-row-'+sprintId);
  const input = document.getElementById('inline-task-input-'+sprintId);
  if (row && input) { row.style.display = 'table-row'; input.value = ''; input.focus(); }
}

function handleInlineTaskKey(event, sprintId) {
  if (event.key === 'Enter') createInlineTask(sprintId);
  else if (event.key === 'Escape') cancelInlineTask(sprintId);
}

function createInlineTask(sprintId) {
  const input = document.getElementById('inline-task-input-'+sprintId);
  const taskName = input.value.trim();
  if (!taskName) { cancelInlineTask(sprintId); return; }
  const tasks = load('saltos-tasks');
  tasks.push({ id: Date.now(), name: taskName, notes: '', priority: 'medium', goalId: '', goal: '', sprint: sprintId, status: 'todo', created: new Date().toISOString() });
  save('saltos-tasks', tasks);
  cancelInlineTask(sprintId);
}

function cancelInlineTask(sprintId) {
  const row = document.getElementById('inline-task-row-'+sprintId);
  const input = document.getElementById('inline-task-input-'+sprintId);
  if (row) row.style.display = 'none';
  if (input) input.value = '';
}

function renderUnassigned() {
  const tasks = load('saltos-tasks').filter(t => !t.sprint);
  const view = document.getElementById('unassignedTasks');
  if (!tasks.length) { view.innerHTML = '<div class="empty-state" style="grid-column: 1/-1;"><div class="empty-state-icon"><i class="fas fa-tasks"></i></div><div class="empty-state-text">No tasks. Drag from sprints or <span class="empty-state-link" onclick="openTaskModal(); event.stopPropagation();">create a new task</span>.</div></div>'; return; }
  let html = '';
  tasks.forEach(t => { html += '<div class="task-card" draggable="true" ondragstart="dragStart(event, '+t.id+')"><div class="task-card-title">'+t.name+'</div><div class="task-card-meta"><span class="badge priority-'+t.priority+'">'+t.priority+'</span>'+(t.goal?'<span class="badge badge-primary">'+t.goal+'</span>':'')+'</div></div>'; });
  view.innerHTML = html;
}

function renderProgress() {
  const sprints = load('saltos-sprints');
  const s = sprints[0];
  const tasks = load('saltos-tasks');
  const view = document.getElementById('progressDash');
  if (!s) { view.innerHTML = '<div class="card"><div class="empty-state"><div class="empty-state-icon"><i class="fas fa-flag"></i></div><div class="empty-state-text">No sprint yet. <span class="empty-state-link" onclick="openSprintModal();">Create one</span></div></div></div>'; return; }
  const st = tasks.filter(t => t.sprint === ''+s.id);
  const d = st.filter(t => t.status === 'done').length;
  const pct = st.length ? Math.round((d/st.length)*100) : 0;
  let html = '<div class="card"><div class="card-title">'+s.name+' — Progress</div><div class="progress-grid"><div class="progress-stat"><div class="progress-value">'+d+'</div><div class="progress-label">Done</div></div><div class="progress-stat"><div class="progress-value">'+st.filter(t=>t.status==='progress').length+'</div><div class="progress-label">In Progress</div></div><div class="progress-stat"><div class="progress-value">'+st.filter(t=>t.status==='review').length+'</div><div class="progress-label">In Review</div></div><div class="progress-stat"><div class="progress-value">'+st.filter(t=>t.status==='todo').length+'</div><div class="progress-label">To Do</div></div></div><div class="progress-bar-container"><div class="progress-bar" style="width:'+pct+'%"></div></div><div class="progress-text">'+pct+'% Complete ('+d+' of '+st.length+' done)</div></div>';
  view.innerHTML = html;
}

function renderDocs() {
  const docs = load('saltos-documents');
  const list = document.getElementById('docsList');
  if (!docs.length) { list.innerHTML = '<div class="empty-state"><div class="empty-state-icon"><i class="fas fa-file-alt"></i></div><div class="empty-state-text">No documents yet</div></div>'; return; }
  list.innerHTML = [...docs].sort((a,b)=>new Date(b.created)-new Date(a.created)).map(d => '<div style="padding: calc(var(--spacing-base)*2); border-bottom: 1px solid var(--border); font-size: 13px;"><div style="font-weight: 600; color: var(--text-primary); margin-bottom: calc(var(--spacing-base)*0.5);">'+d.name+'</div><div style="font-size: 12px; color: var(--text-secondary);">'+d.category+' • '+new Date(d.date).toLocaleDateString()+(d.path?' • '+d.path:'')+'</div></div>').join('');
}

function renderReceipts() {
  const recs = load('saltos-receipts');
  const list = document.getElementById('recList');
  if (!recs.length) { list.innerHTML = '<div class="empty-state"><div class="empty-state-icon"><i class="fas fa-receipt"></i></div><div class="empty-state-text">No receipts yet</div></div>'; return; }
  list.innerHTML = [...recs].sort((a,b)=>new Date(b.date)-new Date(a.date)).map(r => {
    let h = '<div style="padding: calc(var(--spacing-base)*2); border-bottom: 1px solid var(--border); display: flex; justify-content: space-between; align-items: start;"><div><div style="font-weight: 600; color: var(--text-primary); margin-bottom: calc(var(--spacing-base)*0.5);">'+r.vendor+'</div><div style="font-size: 12px; color: var(--text-secondary);">'+r.category+' • '+new Date(r.date).toLocaleDateString()+(r.paymentMethod?' • Paid with: '+r.paymentMethod:'')+(r.notes?' • '+r.notes:'')+'</div>';
    if (r.image) h += '<img src="'+r.image+'" style="max-width: 200px; margin-top: calc(var(--spacing-base)*1); border-radius: 8px;">';
    h += '</div><div style="font-weight: 600; color: var(--accent-primary);">$'+r.amount.toFixed(2)+'</div></div>';
    return h;
  }).join('');
}

function renderFinances() {
  const recs = load('saltos-receipts');
  const tot = recs.reduce((s,r)=>s+r.amount,0);
  const byc = {};
  recs.forEach(r => { byc[r.category] = (byc[r.category] || 0) + r.amount; });
  document.getElementById('fin-total').textContent = '$' + tot.toFixed(2);
  const cd = document.getElementById('fin-bycat');
  if (!Object.keys(byc).length) { cd.innerHTML = '<div class="empty">Add receipts to see categories</div>'; } else { cd.innerHTML = Object.entries(byc).sort((a,b)=>b[1]-a[1]).map(([cat, amt]) => '<div style="padding: calc(var(--spacing-base)*2); border-bottom: 1px solid var(--border);"><div style="font-size: 12px; font-weight: 600; color: var(--text-tertiary); text-transform: uppercase; letter-spacing: 0.3px; margin-bottom: calc(var(--spacing-base)*0.5);">'+cat+'</div><div style="font-size: 18px; font-weight: 700; color: var(--accent-primary);">$'+amt.toFixed(2)+'</div></div>').join(''); }
}

function addDocument() {
  const n = document.getElementById('docName').value.trim();
  const c = document.getElementById('docCategory').value;
  if (!n || !c) { alert('Required'); return; }
  const docs = load('saltos-documents');
  docs.push({id: Date.now(), name: n, category: c, path: document.getElementById('docPath').value.trim(), date: document.getElementById('docDate').value, created: new Date().toISOString()});
  save('saltos-documents', docs);
  document.getElementById('docName').value = '';
  document.getElementById('docPath').value = '';
  document.getElementById('docCategory').value = '';
}

function togglePaymentCard() {
  const paymentType = document.getElementById('recPaymentType').value;
  const cardGroup = document.getElementById('creditCardGroup');
  cardGroup.style.display = paymentType === 'credit-card' ? 'block' : 'none';
}

function addReceipt() {
  const v = document.getElementById('recVendor').value.trim();
  const a = parseFloat(document.getElementById('recAmount').value);
  const c = document.getElementById('recCategory').value;
  const d = document.getElementById('recDate').value;
  const pt = document.getElementById('recPaymentType').value;
  const cc = document.getElementById('recCreditCard').value || null;
  if (!v || !a || !c || !d || !pt) { alert('Required'); return; }
  const f = document.getElementById('recImage').files[0];
  const r = (file) => new Promise((res) => {
    if (!file) { res(null); return; }
    const read = new FileReader();
    read.onload = (e) => res(e.target.result);
    read.readAsDataURL(file);
  });
  r(f).then(img => {
    const recs = load('saltos-receipts');
    const paymentInfo = pt === 'credit-card' ? cc : pt;
    recs.push({id: Date.now(), vendor: v, amount: a, category: c, date: d, paymentMethod: paymentInfo, notes: document.getElementById('recNotes').value.trim(), image: img, created: new Date().toISOString()});
    save('saltos-receipts', recs);
    document.getElementById('recVendor').value = '';
    document.getElementById('recAmount').value = '';
    document.getElementById('recCategory').value = '';
    document.getElementById('recPaymentType').value = '';
    document.getElementById('recCreditCard').value = '';
    document.getElementById('creditCardGroup').style.display = 'none';
    document.getElementById('recNotes').value = '';
    document.getElementById('recImage').value = '';
    document.getElementById('recDate').valueAsDate = new Date();
    refresh();
  });
}

function exportFinances() {
  const recs = load('saltos-receipts');
  const byc = {};
  recs.forEach(r => { byc[r.category] = (byc[r.category] || 0) + r.amount; });
  let txt = CONFIG.companyName + ' - Tax Summary\n===========================\n\n' + new Date().toLocaleDateString() + '\n\nBY CATEGORY:\n';
  Object.entries(byc).sort((a,b)=>b[1]-a[1]).forEach(([c, a]) => { txt += c + ': $' + a.toFixed(2) + '\n'; });
  txt += '\nTOTAL: $' + recs.reduce((s,r)=>s+r.amount,0).toFixed(2);
  const blob = new Blob([txt], {type: 'text/plain'});
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url;
  a.download = 'Tax_Summary.txt';
  a.click();
}

function refresh() { renderSprints(); renderUnassigned(); renderProgress(); renderDocs(); renderReceipts(); renderFinances(); }

function switchTab(name) {
  document.querySelectorAll('.content').forEach(e => e.classList.remove('active'));
  document.querySelectorAll('.nav-item').forEach(e => e.classList.remove('active'));
  document.getElementById(name).classList.add('active');
  event.target.classList.add('active');
  refresh();
}

document.getElementById('docDate').valueAsDate = new Date();
document.getElementById('recDate').valueAsDate = new Date();

if (!load('saltos-epics').length) {
  save('saltos-epics', [{id: 1, name: 'HBS Foundry', desc: ''}, {id: 2, name: 'Product Dev', desc: ''}]);
}

refresh();
initializeDashboard();
checkAuthentication();

document.addEventListener('click', (e) => {
  if (!e.target.closest('.task-field') && !e.target.closest('.task-dropdown')) closeAllDropdowns();
  const newMenu = document.getElementById('newMenu');
  if (newMenu && !e.target.closest('#newMenu') && !e.target.closest('.btn-new-header')) newMenu.style.display = 'none';
});
</script>
</body>
</html>
```

---

## License

Use freely — no attribution required.

Created as a lightweight, customizable dashboard for personal projects and small teams.
