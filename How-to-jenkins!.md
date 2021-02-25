1. เข้าเว็บ https://www.jenkins.io/download/ เพื่อดาวน์โหลด jenkins.war
<img src="https://github.com/kuuhaku1150/Assignment-1/blob/main/image_jenkins/Capture1.PNG?raw=true" width="600">

2. เข้าไปยังโฟลเดอร์ที่เก็บไฟล์ jenkins.war แล้วเปิด Command line เพื่อรันคำสั่งต่อไปนี้ 
 ```
java -jar jenkins.war
 ```

3. เมื่อรันคำสั่งเสร็จแล้วจะได้ password ซึ่ง user คือ admin ซึ่งรหัสผ่าน จะอยู่ที่ this pc -> disk c -> Users -> "name pc" -> .jenkins -> secrets -> initialAdminPassword
<img src="https://github.com/kuuhaku1150/Assignment-1/blob/main/image_jenkins/Capture16.PNG?raw=true" width="600">

4. เปิด Browser ไปที่ http://localhost:8080/ และนำรหัสที่ได้จากข้อ 3 มากรอก 
<img src="https://github.com/kuuhaku1150/Assignment-1/blob/main/image_jenkins/Capture18.PNG?raw=true" width="600">

5. เลือก Install suggested plugins
<img src="https://github.com/kuuhaku1150/Assignment-1/blob/main/image_jenkins/Capture19.PNG?raw=true" width="600">

6. รอโหลดทุกอย่างเสร็จ
<img src="https://github.com/kuuhaku1150/Assignment-1/blob/main/image_jenkins/Capture3.PNG?raw=true" width="600">

7. สร้าง user ใหม่หรือใช้เป็น user admin ที่ jenkins มีมาให้แล้วก็ได้ (แต่ในที่นี้ใช้ user admin ที่ jenkins มีมาให้)
<img src="https://github.com/kuuhaku1150/Assignment-1/blob/main/image_jenkins/Capture4.PNG?raw=true" width="600">

8. กรอกลิ่้งค์ของ jenkins 
<img src="https://github.com/kuuhaku1150/Assignment-1/blob/main/image_jenkins/Capture5.PNG?raw=true" width="600">

9. Jenkins พร้อมใช้แล้ว กด Start using Jenkins เพื่อเริ่มใช้
<img src="https://github.com/kuuhaku1150/Assignment-1/blob/main/image_jenkins/Capture6.PNG?raw=true" width="600">

10. สามารถเข้าใช้ Jenkins ได้แล้วววว
<img src="https://github.com/kuuhaku1150/Assignment-1/blob/main/image_jenkins/Capture7.PNG?raw=true" width="600">



