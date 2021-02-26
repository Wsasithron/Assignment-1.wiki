# Welcome to the Assignment-1 wiki!
## ในวิกินี้จะเป็นขั้นตอนที่ดำเนินการไปทั้งหมด (Step-by-step)ของวิธีการติดตั้ง Jenkins และการตั้งค่า (Configuration) ในการที่จะทำให้ 
 ### <a name="menu"></a>ดังต่อไปนี้
* Jenkins สามารถ Pull code จาก GitHub ได้
* Jenkins สามารถ Compile code ที่เขียนด้วยภาษาต่างๆ เช่น ภาษา Python ได้โดยอัตโนมัติ
* Jenkins สามารถทำงานร่วมกับ Robotframework เพื่อทำการทดสอบระดับ UAT บน Web application ได้
* การติดตั้งและตั้งต่า Robot framework plugin ให้สามารถดูผลลัพธ์การทดสอบของ Robot framework ได้

### <a name="menu"></a> Steps
 * เริ่มจาก Download ไฟล์สำหรับเริ่ม Service Jenkins ก่อนที่
https://jenkins.io/download/
 * โดยในตัวอย่างจะเลือกเป็นไฟล์ jenkins.war เพื่อที่เราจะได้นำมารันโดยใช้ Java ซึ่งสามารถทำที่ระบบปฏิบัติการใดก็ได้ ขอแค่มี Java ติดตั้งอยู่ในเครื่อง โดยเรารันโดยใช้คำสั่ง  java -jar jenkins.war
<img src="image_jenkins/1.jpg" width="500"/>

 * กด enter รันคำสั่งไป รอสักพักหากหน้า Console สังเกตุเห็น
<img src="image_jenkins/2.jpg" width="500"/>

 * เปิด Browser ไปที่หน้า http://localhost:8080
กรอกรหัสกด ‘Install suggested plugins’ รอจนเสร็จตั้งค่าต่าง ๆ จนถึงหน้าหลัก Jenkins
<img src="image_jenkins/3.jpg" width="500"/>

<img src="image_jenkins/4.jpg" width="500"/>

<img src="image_jenkins/5.jpg" width="500"/>

<img src="image_jenkins/5_1.jpg" width="500"/>

<img src="image_jenkins/5_2.jpg" width="500"/>

<img src="image_jenkins/6.jpg" width="500"/>

### <a name="menu"></a> ขั้นตอนการสร้างงานสำหรับ Jenkins

 * เลือกเมนู New Item แล้วมาตั้งชื่อ ในตัวอย่างตั้งชื่อว่า pull_code เลือก Freestyle project แล้วกดปุ่ม OK
<img src="image_jenkins/7.jpg" width="500"/>

 * ต่อไปเป็นส่วนของ Source Code Management เหมือนที่บอกไปข้างต้นว่าเราต้องการทำให้มันสามารถ pull code จาก githubได้นั้นตรงนี้เราจะเลือกไปที่ git และทำการกรอกลิง้ค์ที่อยู่ของโค้ดที่เราจะดึงมาใช้
<img src="image_jenkins/8.jpg" width="500"/>

 * เนื่องจากเราอยากให้ jenkins project ของเราทำงานเป็นแบบ automatic ทุกครั้งที่ source code ใน git มีการถูก commit โดยเราจะเซตเวลาให้ jenkins ตรวจสอบทุกๆนาที่
<img src="image_jenkins/9.jpg" width="500"/>

<img src="image_jenkins/10.jpg" width="500"/>

 * ต่อมาเรามาตรวจสอบกันว่า Job นี้ทำการ Pull Code ของเราลงมาแล้วจริง ๆ(หลังจากได้commit และ push codeขึ้นไปแล้ว)
โดยกดเมนู Workspace *เราจะสามารถบอกได้ว่าเป็นautoหรือไม่ให้สังเกตุ
<img src="image_jenkins/13.jpg" width="500"/>

<img src="image_jenkins/12.jpg" width="500"/>

 * ต่อไปเราอยากให้ Jenkins สามารถทำงานร่วมกับ Robotframework เพื่อทำการทดสอบระดับ UAT บน Web application ได้ในตัวอย่างไฟล์ robot ที่สร้างขึ้นจะเป็นการทดสอบเปิดบราวเซอร์
<img src="image_jenkins/14.jpg" width="500"/>

<img src="image_jenkins/15.jpg" width="500"/>



 
