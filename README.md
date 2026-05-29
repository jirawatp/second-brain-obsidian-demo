# Second Brain Obsidian Demo

บทเรียน interactive สำหรับสอนแนวคิด second brain และ knowledge graph ผ่าน Obsidian และ Claude Desktop

Interactive teaching material for the second brain and knowledge graph concept, built around Obsidian and Claude Desktop.

## Live site

หลังตั้งค่า GitHub Pages เสร็จ หน้าเว็บจะอยู่ที่:

After GitHub Pages is configured, the site is served at:

```
https://jirawatp.github.io/second-brain-obsidian-demo/
```

## มีอะไรในนี้ / What is inside

`index.html` เป็นไฟล์เดียวจบ ไม่มี build step ไม่มี dependency ที่ต้องติดตั้ง ใช้ D3.js จาก CDN เท่านั้น ประกอบด้วย

A single self-contained `index.html`. No build step, nothing to install. It loads D3.js from a CDN and contains:

- มุมมองเปรียบเทียบ folder กับ knowledge graph
- กราฟ knowledge แบบ interactive ของ 35 โน้ตจริง เปิดทีละชั้นเพื่อสอน node, edge, cluster, hub และ bridge
- คำอธิบาย stack สามชิ้น: Obsidian, Claude, Model Context Protocol
- สคริปต์ demo ภาษาไทย 5 เฟส 12 prompt พร้อมปุ่ม copy
- เช็กลิสต์ตั้งค่าทีละขั้น เก็บสถานะไว้ในเบราว์เซอร์

## ดูแบบ local / View locally

เปิดไฟล์ `index.html` ด้วยเบราว์เซอร์ได้ตรงๆ หรือรันเซิร์ฟเวอร์เล็กๆ

Open `index.html` directly in a browser, or run a small local server:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## การ deploy / Deployment

Repo นี้ deploy อัตโนมัติด้วย GitHub Actions ทุกครั้งที่ push ขึ้น `main` ดู workflow ที่ `.github/workflows/deploy.yml`

This repo deploys automatically via GitHub Actions on every push to `main`. See `.github/workflows/deploy.yml`.

ตั้งค่าครั้งเดียว / One-time setup:

1. ไปที่ repo Settings แล้วเลือก Pages
2. ที่ Build and deployment ตั้ง Source เป็น GitHub Actions
3. push ขึ้น `main` แล้ว workflow จะ deploy ให้เอง

Steps:

1. Go to repo Settings, then Pages.
2. Under Build and deployment, set Source to GitHub Actions.
3. Push to `main`. The workflow deploys the site for you.

## เครื่องมือ / Tools

- [Obsidian](https://obsidian.md)
- [Claude](https://claude.ai)
- [Model Context Protocol](https://modelcontextprotocol.io)

## License

ใช้และดัดแปลงต่อได้อิสระ Free to use and adapt.
