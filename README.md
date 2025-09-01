# My-wepsite<!doctype html>
<html lang="ar" dir="rtl">
<head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>مشاركة الموقع (بموافقتك)</title>
</head>
<body style="font-family:system-ui;padding:16px;">
  <h3>شارك موقعك الآن (اختياري)</h3>
  <p>سوف نطلب إذن المتصفح لمشاركة موقعك. سيتم إرسال الإحداثيات فقط إن وافقت.</p>
  <button id="ask">أوافق — أرسل موقعي</button>
  <pre id="out"></pre>
<script>
document.getElementById('ask').onclick = () => {
  if (!navigator.geolocation) return document.getElementById('out').textContent = 'المتصفح لا يدعم الموقع';
  navigator.geolocation.getCurrentPosition(
    p => {
      const lat = p.coords.latitude.toFixed(6), lon = p.coords.longitude.toFixed(6);
      document.getElementById('out').textContent = `الإحداثيات: ${lat}, ${lon}\nدقة: ${Math.round(p.coords.accuracy)} متر\nوقت: ${new Date(p.timestamp).toLocaleString()}`;
      // هنا يمكنك إرسال البيانات لسيرفرك عبر fetch إذا أردت (بموافقة صريحة)
    },
    e => document.getElementById('out').textContent = 'فشل الحصول على الموقع: ' + e.message,
    {enableHighAccuracy:true, timeout:15000}
  );
};
</script>
</body>
</html>
