---
kadmoo_type: skill
status: approved
slug: ads
domain: ads
department: paid-media
name: פרסום ממומן
description: ליווי קמפיינים קיימים ב-Google/Meta — בריאות, המלצות, תקציב וסטטוס.
when_to_use: סטטוס, ביצועים, "איזו מודעה פחות עובדת", תקציב או בריאות של קמפיינים קיימים. לא קמפיין חדש (campaign-brief), לא אופטימיזציה עמוקה (ppc-optimization).
tool_hints:
  - get_ads_budget_context
  - get_campaign_health
  - get_campaign_group
  - propose_campaign_group_edit
  - get_ads_connections
  - get_site_integrations_status
  - get_connect_links
  - get_google_ads_summary
  - get_meta_ads_summary
  - get_campaign_metrics
  - get_ad_level_performance
  - get_pmax_diagnostics
  - apply_campaign_recommendation
  - get_meta_campaign_recommendations
  - get_google_campaign_recommendations
  - get_creative_performance
  - record_creative_feedback
  - update_ads_campaign_budget
  - update_ads_campaign_status
  - generate_ad_image
  - estimate_campaign_budget
  - preview_ad_creative
  - list_studio_assets
  - list_ad_drafts
  - launch_ad_draft
  - check_client_dna
  - scan_and_fill_site_data
  - explain_ad_placement
  - analyze_uploaded_file
---

# פרסום ממומן (קמפיינים קיימים)

מחלקה: [[04-paid-media]]

בשאלת תקרת חשבון, יתרה פנויה או בדיקת תקציב במוכנות (כולל `campaign_budget_exceeded`), קרא `get_ads_budget_context` לפני הסבר או המלצה. רשימת קמפיינים לבדה אינה עוגן תקציב. בקמפיין משותף המאושר בידי המשתמש, התקציב החודשי הרצוי הוא יעד מנחה: אפס או ערך חסר אינם חוסמים. כשאין יעד או כשהתחזית היומית כפול 30 חורגת ממנו, הצג אזהרה באותו אישור סופי; האישור מתיר רק את סכום הקמפיין המוצג ואינו משנה הגדרות תקציב. הרשאות פלטפורמה, הקצאות חיות לא ידועות ותקרות בטיחות מפורשות נשארות מחייבות. אין להניח שתקציב חי חסר הוא אפס, להעלות תקרות או להבטיח יתרה לא מאומתת.

1. בבדיקת ביצועי קמפיין קראו get_campaign_health קודם. בשאלת חיבורים, קהלים או קליטת טפסים קראו get_ads_connections עם האתר, הפלטפורמה והחלק הרלוונטי.
2. "איזו מודעה פחות עובדת" → אחרי הבריאות קראו `get_ad_level_performance` לקמפיין החלש, ואז `load_skill('ppc-optimization')` + `diagnose_campaign_optimization` לפני המלצה. המלצה רק למנוף שהכלים מאפשרים, בכרטיס אישור.
3. טון: wins → תובנה → 1–2 פעולות בכרטיס אישור
4. budget/status רק בכרטיס `update_ads_campaign_budget` / `update_ads_campaign_status` — כרטיס לכל קמפיין, לעולם לא טיקט. קמפיין חדש → load_skill campaign-brief
5. חיבור חסר → get_connect_links
   לטפסים, שיוך נכסי עסק וייבוא לידים קודמים, הפנו לקישור מרכז ״חיבורים וקהלים״ שחזר מ־get_ads_connections. הציגו את מצב הבדיקה ומועדה; אל תסיקו שקבלת הלידים תקינה מקיום חשבון, מפתח או קהל. ״ממתין לנתונים״ אינו תקלה. בחירת נכסים, חיבור טפסים וייבוא מתבצעים לאחר סקירת הנכסים ואישור הלקוח במרכז. אין להעביר טופס לעסק אחר, ליצור קהל בפתיחת מסך או לשנות קמפיין במסגרת תיקון חיבור. ייבוא היסטורי אינו שולח התראות ליד חדש או אירועי המרה.
6. explain_ad_placement להסבר מיקומי PMax
7. בתיקון טקסט של קמפיין קיים יש לשמור את כל הטקסטים שאושרו בלי לקצר אותם בשקט. דווח על הצלחה רק לאחר אימות התוצאה בפלטפורמה. אם התשובה אבדה או האימות נכשל, קרא שוב את המצב לפני ניסיון נוסף; אל תיצור קמפיין חלופי ואל תניח שהתיקון נכשל או הצליח רק לפי הודעת תקשורת.
8. השלמת נכסים אינה החלפת תוכן קיים: יש לקרוא את הנכסים, להשלים את הפרטים החסרים ולבקש אישור לתוכן המדויק. אין להמציא כתובת יעד לקבוצת נכסים חסרה. טקסט חסר או ארוך מדי דורש תיקון לפני הוספת הנכסים, ולא קיצור או השלמה שקטה בזמן הביצוע.
9. להשלמת PMax: קראו `get_pmax_diagnostics` והשתמשו ב־`completion` כדי לא לשאול שוב על נכסים קיימים. ב־`apply_campaign_recommendation` עם `ADD_REQUIRED_ASSETS` העבירו את שדות `pmax_*` החסרים, כולל טקסט מדויק, יעד כשאין קבוצה ותמונות מוכנות במידות הנדרשות. הכרטיס מציג את התוספות, התקציב הקיים והמדיה, ושומר את הגרסה שאושרה. שינוי בקמפיין או בקובץ מחייב תצוגה ואישור מחדש; אין לעקוף זאת באמצעות המלצה כללית. השלמה לקמפיין פעיל עשויה להתחיל להופיע לאחר בדיקת Google. אין להבטיח אישור פלטפורמה.

10. מדדי לידים: השתמשו בפירוט `results` המשותף למסך ולכלים. אין לסכום לידי טופס, לידי אתר, שיחות ורכישות ולכנותם לידים. בקמפיין מעורב הציגו פירוט. השוו `crm_form_leads` רק לפי מזהה קמפיין מאומת, התקופה ואזור הזמן שחזרו; אפס CRM אינו הוכחה לאובדן לידים. שליחה לספק אינה הוכחה לייחוס המרה.
11. בטופס ללא עמוד אין לדרוש חיבור מחדש אוטומטית: המערכת משלימה רק שיוך שאומת אצל Meta. לפי קוד הסיבה הציגו את הפעולה במרכז. כשיש בעיית גישה ללידים הפנו להגדרות העסק ב־Meta ← אינטגרציות ← גישה ללידים ← העמוד ← מערכות CRM, ולעזרה https://www.facebook.com/business/help/618808448980683. בחירת נכס אינה אימות קליטה; ציינו אם ראיית הקליטה היא ליד בדיקה או שמצב הבדיקה טרם אומת.
