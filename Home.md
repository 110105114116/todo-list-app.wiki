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