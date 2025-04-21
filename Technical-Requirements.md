# Technical Requirements

## English
- **Backend**: Laravel 12.
- **Frontend**: Nuxt.js (for SEO support and integration with Laravel via API).
- **Database**: MySQL (for compatibility with Laravel).
- **Deployment**: DigitalOcean (for flexibility and scalability).
- **Performance Requirements**:
  - Support up to 1,000 active merchants and 10,000 active customers in the first year.
  - Page load time under 3 seconds.
  - System uptime of 99.9%.
- **Security Requirements**:
  - HTTPS and AES-256 encryption for sensitive data (e.g., customer data, passwords).
  - PCI-DSS compliance for payment gateway integration.
  - Role-Based Access Control (RBAC) for user permissions.
  - Protection against common attacks (e.g., SQL Injection, XSS) using Laravel’s security features.

---

## العربية
- **الواجهة الخلفية**: Laravel 12.
- **الواجهة الأمامية**: Nuxt.js (لدعم SEO والتكامل مع Laravel عبر API).
- **قاعدة البيانات**: MySQL (للتوافق مع Laravel).
- **النشر**: DigitalOcean (لمرونة وقابلية التوسع).
- **متطلبات الأداء**:
  - دعم حتى 1000 تاجر نشط و10000 عميل نشط في السنة الأولى.
  - وقت تحميل الصفحة أقل من 3 ثوانٍ.
  - توافر النظام بنسبة 99.9%.
- **متطلبات الأمان**:
  - تشفير HTTPS وAES-256 للبيانات الحساسة (مثل بيانات العملاء، كلمات المرور).
  - الامتثال لمعايير PCI-DSS لتكامل بوابة الدفع.
  - التحكم في الوصول بناءً على الأدوار (RBAC) لأذونات المستخدمين.
  - الحماية ضد الهجمات الشائعة (مثل SQL Injection، XSS) باستخدام ميزات أمان Laravel.