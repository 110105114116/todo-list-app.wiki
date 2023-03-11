## เพิ่ม Task
> Test step
1. พิมพ์ชื่อ Task ในช่อง New task
2. คลิกที่ปุ่ม Add task หรือกด Enter
> Expected result
* ข้อมูล Task ที่เพิ่มจะแสดงในช่อง Tasks ด้านล่างของแบบฟอร์ม
---
## มาร์ค Task
> Test step
1. คลิก 1 ครั้งที่ Task ที่ต้องการ
> Expected result
* พื้นหลังของ Task จะเปลี่ยนเป็นสีเขียว และมีขีดกลางที่ชื่อของ Task และ status ในตาราง tasks จะเปลี่ยนจาก incomplete เป็น completed
---
## ยกเลิกมาร์ค Task 
> Test step
1. คลิก 1 ครั้งที่ Task ที่ต้องการ
> Expected result
* พื้นหลังของ Task จะเปลี่ยนเป็นสีเทา และเอาขีดกลางที่ชื่อของ Task ออก และ status ในตาราง tasks จะเปลี่ยนจาก completed เป็น incomplete
---
## ลบ Task
> Test step
1. คลิก 1 ครั้งที่รูปถังขยะข้างหลัง Task ที่ต้องการลบ
> Expected result
* Task ที่เลือกจะหายไป และลบข้อมูล task ใน database
---
## เคลียร์ Task ที่ Completed แล้ว
> Test step
1. คลิกที่ปุ่ม CLEAR COMPLETE
> Expected result
* Tasks ที่ถูกมาร์คไว้จะหายไป แล้วจะเพิ่มวันเวลาที่ deleteat ในตาราง tasks
---
## เคลียร์ Tasks ทั้งหมด
> Test step
1. คลิกที่ปุ่ม CLEAR ALL
> Expected result
* Tasks ทั้งหมดจะหายไป แล้วจะเพิ่มวันเวลาที่ deleteat ในตาราง tasks
---
