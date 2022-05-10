# Flow การค้นหาหลักสูตร
<img src="https://user-images.githubusercontent.com/80274964/167614425-eab4b031-16fd-4aed-aff0-db3d4cc2c6a9.jpg" alt=""/>

* [project management tool](https://trello.com/invite/b/sicSS0Fj/c60e3d9077b85bb85f64977b840b26cd/swdevtool)

## User Flow
<img src="https://user-images.githubusercontent.com/80274964/167572669-3ec9c1d7-4a33-40d8-923d-62c0f125d29f.jpg" alt="" width="900" height="300"/>

1. เมื่อ User เข้าใช้งานเว็บก็จะพบกับหน้า Main
2. คลิก Tab ค้นหาหลักสูตร | ปริญญาโท ที่ sidebar ด้านซ้าย
3. เมื่อผู้ใช้เข้าสู่หน้า "ระบบรับสมัครนักศึกษาระดับปริญญาโท" ผู้ใช้ทำการกรอกชื่อคณะ หรือหลักสูตรที่ต้องการค้นหา
4. ระบบแสดงรายชื่อหลักสูตรที่ตรงกับการค้นหา

## UI Flow
<img src="https://user-images.githubusercontent.com/80274964/167574693-f0dfcf09-e7a4-44fa-ae33-3846d3216dc1.jpg" alt=""  width="900" height="300"/>

## Technical
- ### Frontend
    <img src="https://user-images.githubusercontent.com/80274964/167578082-a361c01a-18e4-4a84-ae26-99aa4929d3a3.jpg" alt="" />

 1. `Design UI` ออกแบบหน้าระบบรับสมัครนักศึกษาระดับปริญญาโท ด้วยการใช้ Figma
 2. `Develop` จะใช้ NextJS และความรู้ Javascript, CSS ในการสร้างหน้า Pages และ Compoents โดยมีการดึงข้อมูลจาก Backend ผ่าน Axios 
 3. `Test` ทดสอบการทำงานจาก Acceptance Tests
 4. `Deploy` การ Deploy จะใช้ Docker 
- ### Backend
    <img src="https://user-images.githubusercontent.com/80274964/167576675-d3c3eddd-da7c-48f8-91d7-32bde90f4561.jpg" alt=""  />

 1. `Design API` ออกแบบ API ในการจัดการข้อมูลของหน้าระบบรับสมัครนักศึกษาระดับปริญญาโท รูปแบบการ Request โดยกำหนด API Method GET  และรูปแบบการ Response ในรูปแบบของ JSON  ของ API ในการทำ Request
 2. `Develop` จะใช้ NodeJS ในการสร้างและการทำงานของ API
 3. `Test` ทดสอบการ Request และ Response ของ API ว่าเป็นไปอย่างที่ออกแบบหรือไม่
 4. `Deploy` การ Deploy จะใช้ Docker
## Database
<img src="https://user-images.githubusercontent.com/80274964/167577079-6b44f735-b51b-416c-94b4-9bfb46225c45.jpg" alt=""  height="450"/>