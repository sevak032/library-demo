स्वास्तिक हिंदी लाइब्रेरी — Modern Frontend Prototype

चलाने के लिए:
1. ZIP Extract करें.
2. index.html को Chrome में खोलें.
3. Student login बनाने के लिए footer के Admin Login पर जाएँ.
4. Demo admin:
   Email: admin@svashtik.demo
   Password: LibraryDemo123!
5. Admin Panel > Students में student account बनाएं.
6. Student Login में उसी Student ID और PIN से login करें.

जरूरी SETTINGS:
index.html के script में SETTINGS object में ये बदलें:
- whatsappNumber: admin का WhatsApp number, country code सहित, + या spaces के बिना.
- libraryLatitude और libraryLongitude: लाइब्रेरी के सही GPS coordinates.
- allowedRadiusMeters: library के आसपास check-in radius.
- totalSeats और occupiedSeats: सीटों की संख्या.

Features:
- Responsive modern interface, animations, facilities, photo gallery और sample video
- Admission form WhatsApp message खोलता है
- Student ID/PIN demo login
- Geolocation distance check-in, check-out और session duration
- Attendance history, weekly/monthly study reports
- Admin student accounts, enquiry records, review moderation, notices
- Export data JSON

महत्वपूर्ण सीमाएँ:
यह frontend/localStorage demo है, production-ready system नहीं।
- हर browser/device का data अलग होगा; multi-device shared database नहीं है.
- Browser localStorage/JS में stored PIN सुरक्षित नहीं होता.
- Browser बंद होने, permissions या GPS inaccuracies से attendance प्रभावित हो सकती है.
- WhatsApp भेजने के बजाय user के device में WhatsApp chat खोलता है; user को send करना होगा.
- GPS location spoofing संभव है; यह anti-cheat attendance system नहीं है.
- असली उपयोग के लिए backend API + database + secure authentication + HTTPS + privacy/consent policy बनवाएँ.
- Photo/video links demo assets हैं; अपनी लाइब्रेरी की वास्तविक media से बदलें.
