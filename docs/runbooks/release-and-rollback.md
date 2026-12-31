# ปล่อยรุ่นใหม่และย้อนกลับ

รันด้วย Docker Compose บนเครื่อง lab ภาพรวมอยู่ใน [16-deployment](../diagrams/16-deployment.md)

## ปล่อย

1. CI ของ commit ใน `main` ต้องผ่าน (ตรวจ compose ทุก profile)
2. จดรุ่นที่ใช้อยู่ไว้ก่อน: `git rev-parse HEAD`
3. สำรอง volume ของบริการที่จะเปลี่ยนรุ่นหลัก เช่นฐานข้อมูลของ Frappe
4. `git pull --ff-only` แล้วใน `infra/self-hosted-stack` สั่ง `docker compose up -d <บริการที่เปลี่ยน>` ทีละตัว

## ย้อนกลับ

1. `git switch --detach <รุ่นที่จดไว้>`
2. `docker compose up -d <บริการนั้น>` จะกลับไปใช้ image รุ่นเดิมที่ไฟล์ compose รุ่นนั้นระบุ
3. ถ้ารุ่นใหม่แปลงข้อมูลไปแล้ว รุ่นเก่าอาจอ่านไม่ได้ ต้องคืนข้อมูลจากสำเนาในข้อ 3 ของการปล่อย

ห้ามใช้ `docker compose down -v` เพราะลบข้อมูลทุก volume

## ก่อนถือว่าเสร็จ

`docker compose ps` ไม่มีบริการที่ restart วนหรือ unhealthy
