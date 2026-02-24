---
marp: true
theme: custom
size: 16:9
paginate: true
footer: "NativePHP Mobile Development Lab"
header: "Lab - NativePHP"
---

<style>
  :root {
    --primary: #06b6d4;
    --secondary: #f97316;
    --success: #10b981;
    --warning: #f59e0b;
    --dark: #0f172a;
    --light: #f8fafc;
    --text: #f1f5f9;
  }

  * {
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  }

  section {
    background: linear-gradient(135deg, #0f172a 0%, #1e293b 100%);
    color: var(--text);
    padding: 40px 50px;
    position: relative;
    overflow: hidden;
  }

  section::before {
    content: '';
    position: absolute;
    top: -50%;
    right: -10%;
    width: 600px;
    height: 600px;
    background: radial-gradient(circle, rgba(6, 182, 212, 0.08) 0%, transparent 70%);
    border-radius: 50%;
    pointer-events: none;
  }

  section > * {
    position: relative;
    z-index: 1;
  }

  h1 {
    color: var(--primary);
    font-size: 2.5em;
    margin: 0;
    font-weight: 700;
    text-shadow: 2px 2px 8px rgba(0, 0, 0, 0.4);
    letter-spacing: -0.5px;
    line-height: 1.1;
  }

  h2 {
    color: var(--secondary);
    font-size: 1.8em;
    border-bottom: 4px solid;
    border-image: linear-gradient(90deg, var(--primary) 100%, var(--secondary) 0%) 1;
    padding-bottom: 12px;
    margin-top: 18px;
    margin-bottom: 15px;
    font-weight: 700;
  }

  h3 {
    color: var(--primary);
    font-size: 1.2em;
    margin-top: 15px;
    margin-bottom: 10px;
    font-weight: 600;
  }

  code {
    background: #1e293b;
    color: #06b6d4;
    padding: 4px 10px;
    border-radius: 5px;
    font-size: 0.9em;
    font-family: 'Courier New', monospace;
    box-shadow: 0 1px 3px rgba(0,0,0,0.4);
    border: 1px solid rgba(6, 182, 212, 0.3);
  }

  pre {
    background: linear-gradient(135deg, #1a1f35 0%, #0f172a 100%);
    color: #e2e8f0;
    padding: 16px;
    border-radius: 10px;
    font-size: 0.8em;
    border-left: 5px solid var(--primary);
    border: 1px solid rgba(6, 182, 212, 0.2);
    box-shadow: 0 4px 12px rgba(0,0,0,0.3), inset 0 1px 0 rgba(255,255,255,0.05);
    overflow-x: auto;
    margin: 12px 0;
  }

  pre::-webkit-scrollbar {
    height: 8px;
  }

  pre::-webkit-scrollbar-track {
    background: #1e293b;
    border-radius: 4px;
  }

  pre::-webkit-scrollbar-thumb {
    background: var(--primary);
    border-radius: 4px;
  }

  ul, ol {
    font-size: 0.95em;
    line-height: 1.6;
    margin: 12px 0;
  }

  li {
    margin: 8px 0;
    padding-left: 8px;
  }

  ul li:before {
    content: "▸ ";
    color: var(--primary);
    font-weight: bold;
    margin-right: 10px;
  }

  strong {
    color: var(--secondary);
    font-weight: 700;
    background: linear-gradient(120deg, rgba(249, 115, 22, 0.1), rgba(6, 182, 212, 0.1));
    padding: 2px 6px;
    border-radius: 3px;
  }

  section.title {
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    background: linear-gradient(135deg, var(--primary) 0%, var(--secondary) 100%);
    color: white;
    text-align: center;
    box-shadow: inset 0 0 60px rgba(0,0,0,0.08);
  }

  section.title::before {
    background: radial-gradient(circle at 20% 50%, rgba(255,255,255,0.12) 0%, transparent 50%);
  }

  section.title h1 {
    color: white;
    font-size: 3em;
    margin-bottom: 15px;
    text-shadow: 4px 4px 12px rgba(0,0,0,0.5);
    font-weight: 800;
  }

  section.title p {
    font-size: 1.2em;
    opacity: 0.98;
    font-weight: 500;
  }

  .success {
    color: var(--success);
    font-weight: 700;
    background: rgba(16, 185, 129, 0.1);
    padding: 2px 6px;
    border-radius: 3px;
  }

  .highlight {
    background: linear-gradient(120deg, rgba(6, 182, 212, 0.1), rgba(249, 115, 22, 0.1));
    padding: 15px;
    border-radius: 10px;
    border-left: 5px solid var(--secondary);
    border-right: 1px solid rgba(6, 182, 212, 0.2);
    margin: 12px 0;
    box-shadow: 0 3px 10px rgba(0, 0, 0, 0.3);
    backdrop-filter: blur(10px);
  }

  .highlight strong {
    color: var(--secondary);
  }

  .grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 20px;
    margin-top: 15px;
  }

  table {
    width: 100%;
    border-collapse: collapse;
    margin: 15px 0;
    box-shadow: 0 4px 12px rgba(0,0,0,0.3);
    border-radius: 10px;
    overflow: hidden;
  }

  th {
    background: linear-gradient(135deg, var(--primary) 0%, var(--secondary) 100%);
    color: white;
    padding: 12px 10px;
    text-align: left;
    font-weight: 700;
    font-size: 0.9em;
  }

  td {
    padding: 10px;
    border-bottom: 1px solid #334155;
    background: linear-gradient(90deg, rgba(30, 41, 59, 0.5) 0%, rgba(15, 23, 42, 0.5) 100%);
  }

  tr:hover {
    background: linear-gradient(90deg, rgba(6, 182, 212, 0.1) 0%, rgba(30, 41, 59, 0.5) 100%);
  }

  tr:last-child td {
    border-bottom: none;
  }

  footer, header {
    font-weight: 600;
    opacity: 0.9;
    letter-spacing: 0.5px;
  }
</style>

<!-- _class: title -->

# 🚀 NativePHP Mobile Development
## From Laravel Web App to Native Mobile

---

## 📋 Today's Journey

- **Part 1:** Create a Normal Laravel Hello World App
- **Part 2:** Convert It Into a Mobile App
- **Result:** Same code, multiple platforms!

---

<!-- _class: title -->

# PART 1 — Create a Normal Laravel Hello World App

---

## ✅ Step 1: Create the Laravel Project

```bash
composer create-project laravel/laravel hello-mobile-app
```

**Move into the project:**

```bash
cd hello-mobile-app
```

---

## ✅ Step 2: Run Laravel (Web Mode)

```bash
php artisan serve
```

**Open in browser:**

```
http://127.0.0.1:8000
```

<div class="highlight">
You'll see the default Laravel page 👋
</div>

---

## ✅ Step 3: Create a Simple Hello World Route

**Open:** `routes/web.php`

```php
<?php

use Illuminate\Support\Facades\Route;

Route::get('/', function () {
    return "<h1 style='text-align:center;margin-top:100px;'>
            Hello World from Laravel 🚀</h1>";
});
```

**Refresh your browser** to see the changes ✨

---

<!-- _class: title -->

# 🎉 You now have a working Laravel Hello World web app!

---

<!-- _class: title -->

# PART 2 — Convert It Into a Mobile App

Now we turn this web app into a native mobile app!

---

## ✅ Step 4: Install NativePHP Mobile

**Inside your project:**

```bash
composer require nativephp/mobile
```

<div class="highlight">
This adds mobile capabilities to your Laravel project
</div>

---

## ✅ Step 5: Run NativePHP Installer

```bash
php artisan native:install
```

**This creates:**
- `config/nativephp.php`
- `app/Providers/NativeAppServiceProvider.php`
- Mobile build setup files

<div class="highlight">
Your web app still works normally! ✓
</div>

---

## ✅ Step 6: Make It Mobile-Friendly

**Update your route with viewport support:**

```php
Route::get('/', function () {
    return "
    <!DOCTYPE html>
    <html>
    <head>
        <meta name='viewport' 
              content='width=device-width, initial-scale=1'>
        <title>Hello Mobile</title>
    </head>
    <body style='text-align:center;margin-top:100px;
                 font-family:sans-serif;'>
        <h1>Hello World from NativePHP Mobile 📱</h1>
    </body>
    </html>
    ";
});
```

---

## ✅ Step 7: Run as Android App

**Make sure:**
- ✓ Android Studio is installed
- ✓ Emulator is running

**Then run:**
```bash
php artisan native:run android
```

**It will:**
- Build the Android project
- Launch emulator
- Install your app
- Open it automatically

---

<!-- _class: title -->

# 🎉 You now have a mobile app built from your Laravel project!

---

## 📦 To Generate an APK

```bash
php artisan native:build android
```

**The APK will be inside the `build` folder**

Ready for distribution! 🚀

---

## 🧠 What Just Happened?

**You accomplished:**

- ✨ Built a Laravel web app
- 📱 Installed NativePHP Mobile
- 🔧 Wrapped the web app into a native Android app
- 💪 Did NOT rewrite anything in Flutter or React Native

<div class="highlight">
<strong>Same codebase. Two platforms.</strong>
</div>

---

<!-- _class: title -->

# 🎓 Summary

**The Power of NativePHP:**
- Single Laravel codebase
- Multiple platform outputs
- No context switching
- Native performance

**Your Next Steps:** Deploy and Share! 🚀
