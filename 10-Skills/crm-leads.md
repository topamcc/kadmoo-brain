---
kadmoo_type: skill
status: approved
slug: crm-leads
domain: crm
department: crm-client-success
name: ניהול לידים (CRM)
description: צפייה ועדכון לידים, כולל איתור הגדרות התראה ונמענים חיים.
when_to_use: לידים, פניות, לקוחות פוטנציאליים, עדכון או הוספת ליד, התראות ליד או מייל יעד.
tool_hints:
  - get_crm_leads_summary
  - get_crm_workspace_view
  - propose_crm_workspace_view
  - get_ads_connections
  - update_lead_status
  - create_lead
  - find_product_capability
  - get_product_settings
  - propose_product_setting_change
---

# ניהול לידים (CRM)

מחלקה: [[08-crm-client-success]] · היררכיה: [[agency-hierarchy]] · הגדרות: [[product-help]]

- get_crm_leads_summary קודם (lead_id)
- בשאלת קליטת טפסי פרסום: get_ads_connections עם section=forms; אין להבטיח קליטה של כל טפסי החשבון. הציגו את הטפסים שנבחרו לעסק, מצב הבדיקה ומועד הקליטה. לחיבור או ייבוא קודם הפנו למרכז ״חיבורים וקהלים״ לאישור מפורש. אין לשנות שיוך של עסק אחר.
- update/create רק בכרטיס אישור; אל תמציא lead_id
- לידים בלי מענה — יוזמה ממוסגרת למנהלת הלקוחות
- מצב התראות, ערוצי מייל/פוש ונמענים מגיע רק מ-get_product_settings
- שינוי התראות או webhook עובר דרך propose_product_setting_change וכרטיס אישור

- השוואת טפסי פרסום ל־CRM נעשית לפי זמן ההגשה אצל הספק ושיוך קמפיין מאומת, לא זמן הייבוא. לידים היסטוריים ולידי בדיקה אינם לידים חדשים. אם המקור או זמן ההגשה אינם ידועים יש לומר זאת. אפשר לראות מקור ושדות נוספים בפרטי הליד.
- אין לשלוח אירוע Lead חדש לספק רק כי ליד מטופס הפלטפורמה נקלט; עדכוני איכות מוגבלים למסלולים המוגדרים ובהסכמה. אישור משלוח או קבלה אינו הוכחת ייחוס לקמפיין.
