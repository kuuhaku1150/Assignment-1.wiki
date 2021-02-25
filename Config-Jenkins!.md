1. เข้าไปที่ Manage Jenkins
<img src="https://github.com/kuuhaku1150/Assignment-1/blob/main/image_jenkins/Capture10.PNG?raw=true" width="300" height="500">

2. เลือกไปที่ Manage Plugins 
<img src="https://github.com/kuuhaku1150/Assignment-1/blob/main/image_jenkins/Capture8.PNG?raw=true" width="600">

3. พิมพ์ที่ช่องค้นหา ค้นหา Robot Framework หลังจากนั้นกด Download
<img src="https://github.com/kuuhaku1150/Assignment-1/blob/main/image_jenkins/Capture9.PNG?raw=true" width="600">

4. เลือกไปที่ New Item
<img src="https://github.com/kuuhaku1150/Assignment-1/blob/main/image_jenkins/Capture10.PNG?raw=true" width="300" height="500">

5. ตั้งชื่อโปรเจคแล้วเลือกไปที่ Freestyle Project
<img src="https://github.com/kuuhaku1150/Assignment-1/blob/main/image_jenkins/Capture11.PNG?raw=true" width="600">

6. เลือก Git และกรอก url git repository ของเราที่ต้องการจะให้ทำงานบน Jenkins
<img src="https://github.com/kuuhaku1150/Assignment-1/blob/main/image_jenkins/Capture12.PNG?raw=true" width="600">

7. หลังจากนั้นเลือก Poll SCM และใส่ * * * * * ลงในช่องว่าง เป็นการสั่งให้ Jenkins ทำการตรวจสอบ Source Code บน Repository ว่ามีการเปลี่ยนแปลงหรือใหม่ในทุกๆ 1 นาที 
<img src="https://github.com/kuuhaku1150/Assignment-1/blob/main/image_jenkins/Capture13.PNG?raw=true" width="600">

8. ในหน้า build ให้เลือก Windown -> Execute Windows batch command ตามด้วยคำสั่ง robot ./robotframework/test.robot (เป็นคำสั่งให้ Jenkins รัน test.robot)
<img src="https://github.com/kuuhaku1150/Assignment-1/blob/main/image_jenkins/Capture14.PNG?raw=true" width="600">

9. หลังจากนั้นกด save แล้วรอสักพักเพิ่อรอไฟล์ประมวณผล และดูการทำงาน
<img src="https://github.com/kuuhaku1150/Assignment-1/blob/main/image_jenkins/Capture15.PNG?raw=true" width="600">
