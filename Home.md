# APIs Test Cases
#

## Get tasks
> Test step
1. ส่งคำขอ GET ไปที่ http://localhost:3333/tasks
> Expected result
* ตอบกลับ http status 200
* ส่ง JSON กลับมา
> Actual result
```
[
  {
    "id": 1,
    "title": "ทดสอบ",
    "status": "completed",
    "isDelete": false,
    "createdat": "2023-03-11T03:16:00.611Z",
    "updatedat": "2023-03-11T05:38:34.786Z",
    "deletedat": null
  },
	{...}
]
```
---

## Add task
> Test step
1. ส่งคำขอ POST ไปที่ http://localhost:3333/tasks
2. ระบุ body request `{ "title": "test" }`
> Expected result
* ตอบกลับ status 201
* ส่ง JSON กลับมา
> Actual result
```
{
  "title": "test",
  "deletedat": null,
  "id": 5,
  "status": "incompleted",
  "isDelete": false,
  "createdat": "2023-03-11T06:12:17.605Z",
  "updatedat": "2023-03-11T06:12:17.605Z"
}
```
---
## Update task status
> Test step
1. ส่งคำขอ PUT ไปที่ http://localhost:3333/tasks/:id
2. ระบุ params เป็น id ของ task
> Expected result
* ตอบกลับ status 200
* ส่ง String กลับมา โดยถ้า status ของ task เป็น completed จะส่ง incompleted กลับมา หรือถ้า status ของ task เป็น incompleted จะส่ง completed กลับมา
> Actual result
```
completed
# or
incompleted
```
---
## Delete task
> Test step
1. ส่งคำขอ DELETE ไปที่ http://localhost:3333/tasks/:id
2. ระบุ params เป็น id ของ task
> Expected result
* ตอบกลับ status 200
* ส่ง JSON กลับมา
> Actual result
```
{
  "raw": [],
  "affected": 1
}
```
---
## Clear all tasks
> Test step
1. ส่งคำขอ DELETE ไปที่ http://localhost:3333/tasks/clearall
> Expected result
* ตอบกลับ status 200
* ส่ง JSON กลับมา
> Actual result
```
{
  "generatedMaps": [],
  "raw": [],
  "affected": 3
}
```
---
## Clear all complete tasks
> Test step
1. ส่งคำขอ DELETE ไปที่ http://localhost:3333/tasks/clearcompleted
> Expected result
* ตอบกลับ status 200
* ส่ง JSON กลับมา
> Actual result
```
{
  "generatedMaps": [],
  "raw": [],
  "affected": 2
}
```
---
# Test Cases
#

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
