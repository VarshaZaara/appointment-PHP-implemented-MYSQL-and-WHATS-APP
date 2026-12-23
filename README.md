# appointment-PHP-implemented-MYSQL-and-WHATS-APP
No, your patient data will not appear in your website's browser URL when saving to MySQL or an Excel/CSV sheet.
Here is how your current setup handles the data:

1. Saving to MySQL or Excel (POST Request Body)

In your JavaScript file, the form sends data using fetch() with method: 'POST' and body: JSON.stringify(...):
• Where the data goes: It travels inside the hidden HTTP request body directly to /Server/save_appointment.php.
• What stays in the URL: Your address bar stays clean at localhost:8000/appointment.php (as shown in your screenshot), and no patient name, phone number, or treatment details are added to the URL.

2. When Data Does Appear in a URL

• GET forms: Only if a form uses method="GET" (or has no method attribute) without JavaScript e.preventDefault(), the browser puts form fields into the URL like ?pName=...&pPhone=.... Because your form has method="POST" and your JS calls e.preventDefault(), this will not happen.
• WhatsApp redirect link: After saving to your database or Excel sheet, your script opens https://wa.me... in a new tab. That external WhatsApp link includes the pre-filled message text in its URL so WhatsApp can auto-populate the chat box for the patient.
If you'd like to save the appointments into an Excel/CSV file instead of (or alongside) MySQL, share your Server/save_appointment.php code and I can update it for you.
Try without personalization

IF THE CODE IMPLEMENTED in javascript then url have data?

No, implementing the save logic in JavaScript will not put your patient data in your website's URL as long as you send it via a POST request (fetch with method: 'POST') and prevent default form submission (e.preventDefault()).
Here is the exact difference between the two parts of your JavaScript code:

1. Saving to MySQL / Excel (fetch with POST) — No data in URL

• When your JavaScript runs fetch('/Server/save_appointment.php', { method: 'POST', body: JSON.stringify(...) }), the data is sent silently in the background inside the HTTP request body.
• Your browser's address bar stays completely unchanged (localhost:8000/appointment.php), and no patient details appear in your site's URL.

2. Opening WhatsApp (wa.me) — Data in the external WhatsApp URL only

• The only place your JavaScript puts data into a URL is on this line:
const whatsappURL = ${WA_BASE_URL}?text=${encodeURIComponent(message)};
• That URL belongs to WhatsApp (https://wa.me...) and opens in a separate tab so WhatsApp can pre-fill the message for the patient. It never adds data to your own website's URL.

One Small Tip to Keep in Mind

Because JavaScript runs in the user's browser, it cannot connect directly to a MySQL database on its own—it must send that POST request to a backend script like save_appointment.php (or a Google Apps Script / Sheet API if saving directly to Google Sheets/Excel).
Are you planning to save the appointments to MySQL, a local CSV/Excel file via PHP, or Google Sheets? Let me know and I can share the exact backend code for it.
