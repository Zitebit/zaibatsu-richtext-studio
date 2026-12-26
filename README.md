# Zaibatsu RichText Studio V1.1.0
**Final Stable Release — Release Candidate (RC)** · 26 ธันวาคม 2026

เครื่องมือชุมชนสำหรับออกแบบ RichText ของตัวละครใน Zaibatsu บน Roblox โดย Zitebit และ ChatGPT (AI-assisted development) ไม่ใช่ผลิตภัณฑ์ทางการของ Roblox หรือ Zaibatsu

## เริ่มต้น / Quick start
1. เปิด `index.html` ในเบราว์เซอร์ที่รองรับ JavaScript (แนะนำใช้งานจาก HTTPS; การเปิดไฟล์โดยตรงอาจจำกัด Clipboard, Storage และ Font API)
2. เลือก Name, Traits หรือ Biography; พิมพ์ข้อความใน Visual หรือแก้แท็กใน Source
3. คลุมข้อความแล้วเลือกฟอนต์ สี ขนาด หรือน้ำหนัก ตรวจ Preview และ Byte counter
4. ใช้ Optimize เมื่อมีไบต์ที่ลดได้ ตรวจผลลัพธ์ แล้ว Copy RichText ไปวางในช่องที่ตรงกันในเกม
5. เปิด My characters เพื่อสลับงานและสำรองข้อมูล JSON ใน Import & export ก่อนล้างข้อมูลเว็บหรืออัปเดต

Open index.html → choose a field → select and format text → check preview and byte budget → optimize if beneficial → copy RichText into the matching in-game field. Use JSON export for regular backups. Preview is a simulation, not a guarantee of the game's filtering, renderer, font coverage or layout.

## 1. ขีดจำกัดและความเข้ากันได้
| ช่อง | เพดานที่ใช้ในเครื่องมือ | อักษร ASCII ล้วน | อักษรไทยล้วนที่ใช้ 3 B ต่อ code point |
|---|---:|---:|---:|
| Name | 70 B | 70 | 23 |
| Traits | 100 B | 100 | 33 |
| Biography | 708 B | 708 | 236 |

ขีดจำกัดเป็นผลการสำรวจของผู้ใช้และสมมติฐาน UTF-8 ของเครื่องมือ ไม่ใช่เอกสารรับรองจากเกม ภาษาไทยรวมสระ/วรรณยุกต์แต่ละ code point, อีโมจิอาจมากกว่า 4 B ต่อ glyph และแท็ก RichText ใช้ไบต์ด้วย ตัวนับอ่านโค้ดจริงทั้งข้อความและมาร์กอัป เช่น `<b>Hi</b>` = 9 B. เปิด/ปิดการบังคับขีดจำกัดใน Settings ตามต้องการ; การปิดไม่ได้เปลี่ยนข้อจำกัดจริงของเกม

## 2. ตัวแก้ไขและการเลือกข้อความ
- **Visual:** คลุมข้อความก่อนใช้ ตัวหนา เอียง ขีดเส้นใต้ ขีดฆ่า สี ฟอนต์ หรือขนาด; การปรับบนช่วงเลือกไม่เปลี่ยนข้อความส่วนอื่น ตรวจสถานะของแถบเครื่องมือ
- **Source:** แก้แท็ก Roblox ด้วยตนเอง เช่น `<font color="#f77">Hello</font>`; ตรวจ tag mismatch และ unsupported markup ก่อนคัดลอก
- เลือกขนาดที่กำหนดเองด้วยช่องตัวเลขหรือปุ่มปรับขนาด; คลิกขวาบน Desktop เพื่อเมนูลัด ใช้ Shift+คลิกขวาหากต้องการเมนูเบราว์เซอร์
- Undo/Redo ใช้ย้อน/ทำซ้ำในตัวแก้ไข ประวัติไม่ได้แทน JSON backup
- Paste Cleaner ใช้สำหรับทำความสะอาดข้อความก่อนนำเข้า ไม่ควรนำ HTML ที่ไม่ทราบแหล่งมาวางโดยตรง
- Color history และ Favorite fonts ช่วยใช้รูปแบบซ้ำ ไม่ได้รวมเป็น built-in templates

## 3. คลังฟอนต์และมือถือ
- เปิด Font library เพื่อค้นหา เลือกโปรด ดูตัวอย่าง และลองชื่อฟอนต์ที่กำหนดเอง รองรับฟอนต์นำเข้าเพื่อ preview ตามสิทธิ์ของไฟล์
- สถานะ Matching family, Substitute หรือ Unavailable บอกความเหมือนโดยประมาณ ไม่ใช่การรับรองการรองรับ Roblox; ภาษาและ glyph ของเครื่องอาจใช้ fallback แยกต่างหาก
- บนโทรศัพท์/แท็บเล็ต คลุมข้อความใน Visual แล้วเปิด Picker: แผ่นด้านล่างแสดงตัวอย่างข้อความที่เลือกจริง ลองหลายฟอนต์ได้โดยไม่ปิด ไม่ควรเปิดแป้นพิมพ์ของ editor เอง; แตะช่องค้นหาหรือตัวแก้ไขเมื่อต้องการพิมพ์
- ปิด Picker เมื่อพอใจ; Floating Toolbar กลับสู่สถานะเดิม การเลือกใหม่หรือสลับช่องควรยกเลิกช่วงเดิม
- หากไม่โหลด ให้ตรวจตัวเลือก online font, เครือข่าย, ฟอนต์ฝัง และป้าย fallback; ปิด online fonts สำหรับใช้งานออฟไลน์
- Font enum ของ Roblox: https://create.roblox.com/docs/reference/engine/enums/Font

## 4. Advanced tools และ Optimize
- Gradient / Multi-color: เลือกช่วงหรือทั้งช่อง ทดลองสีและตรวจ byte usage ก่อน Apply; การไล่สีหลายจุดสร้างแท็กเพิ่มเติม
- Formatting Inspector: ตรวจรูปแบบแท็กและคำเตือน; Find & Replace: ค้นและแทนที่ข้อความ ตรวจช่วงและผลหลังเปลี่ยน; Format Painter: จับรูปแบบแล้วนำไปใช้กับช่วงใหม่
- Advanced Formatting: Stroke และ Text Transparency แยกกัน ใช้ HSV/RGB/Hex, ค่าตัวเลขและ slider; ตรวจ Realtime Preview แล้ว Apply, Remove หรือ Reset ตามชนิดการตกแต่ง
- Optimize จะเปิดเมื่อสามารถลด UTF-8 bytes ได้และการตรวจลายเซ็นรูปแบบภายในเทียบเท่าเดิม; ค่าที่ลดได้ต้องตรวจจากผลจริง เช่น #FF7777 → #f77 ประหยัด 3 B, #AABBCC → #abc ประหยัด 3 B, แต่ #123456 ลดเป็น 3 หลักไม่ได้
- ข้อความที่ malformed, รูปแบบที่ไม่รู้จัก, ไม่มีไบต์ลดได้ หรือข้อความเกินเพดานความปลอดภัยของ optimizer จะไม่ถูกบังคับลด การเทียบภายในไม่ใช่ผลทดสอบ renderer ของเกม ตรวจและ Undo หากไม่ตรงความต้องการ

## 5. Preview
| โหมด | ข้อมูล |
|---|---|
| Single | ช่องที่กำลังแก้ |
| Profile | Name และ Biography เท่านั้น |
| Overhead | Name และ Traits เท่านั้น; Avatar R6 และ Name Gradient/Shading เดิม |

เลือก Background, Scale, Width, Wrap; Overhead มี Distance จำลองระยะ ไม่ใช่กล้องจริงในเกม. Capture before → Compare เพื่อดูการเปลี่ยนแปลง; Expand เพื่อขยาย; PNG เพื่อส่งออกภาพจำลอง (ไม่ใช่ภาพเกม). รูปพื้นหลังอัปโหลดอาจไม่รวมอยู่ใน backup. หลีกเลี่ยงภาพหรือฟอนต์ที่ไม่มีสิทธิ์ใช้

## 6. ตัวละคร รูปแบบ และข้อมูล
- My characters: สร้าง เปลี่ยนชื่อ ทำสำเนา ลบ หรือสลับตัวละคร ชื่อรายการไม่ใช่ค่า Name ในเกม
- Custom Presets: ตั้งชื่อรูปแบบ เลือกฟอนต์ ขนาด สี/ขอบ HSV/RGB/Hex ดู sample แล้ว Save; คลุมข้อความแล้ว Apply to selection. ไม่มี Built-in Presets หรือ Character Templates
- Autosave เก็บในเครื่องตามเว็บ origin เดิม. Export JSON จาก Import & export แล้วเก็บไฟล์นอกเบราว์เซอร์; ตรวจตัวเลือก merge, replace, skip, keep both ก่อน Import และตรวจตัวละคร/ข้อความ
- Data recovery ใช้ checkpoint ในเครื่อง (จำนวนจำกัดตามพื้นที่) ไม่ใช่ cloud sync; การล้างข้อมูลเว็บ, private mode, เปลี่ยน origin หรือ storage quota อาจทำให้ข้อมูลหาย
- หาก Save แจ้งล้มเหลว ให้ Export สำรองฉุกเฉินก่อนปิดแท็บ. ไฟล์ฟอนต์/ภาพอัปโหลดอาจไม่ถูกรวมใน JSON

## 7. พื้นที่ทำงาน และการเข้าถึง
- Desktop: workspace สองฝั่ง ตัวแก้ไข/Preview; ปรับสัดส่วน Focus mode และ collapse เครื่องมือรอง. Mobile: เลือกแท็บ Editor/Preview; dialogs/bottom sheet ปรับตามจอ
- Settings: Appearance, Editor, Fonts, Audio และหมวดอื่น ๆ; Dark, Light, System, motion ลด/ปิด, language, ตัวเลือกการจำลอง
- Notification Center แสดงสถานะและประวัติ, Changelog แสดงรุ่น, Guide มีหัวข้อและ Tour, About ให้เครดิต. Command Palette ค้นคำสั่งได้
- Tooltip ปรากฏเมื่อชี้/โฟกัส/แตะค้างตามอุปกรณ์. แป้นลัดต่อไปนี้เป็นของแอป; OS/เบราว์เซอร์อาจจับก่อน

| Shortcut | Action |
|---|---|
| Ctrl+K | Command Palette |
| Ctrl+/ | Shortcuts |
| Ctrl+S | Save |
| Ctrl+B / I / U | Bold / Italic / Underline |
| Ctrl+Z / Ctrl+Shift+Z | Undo / Redo |
| Ctrl+F | Find & Replace |
| Ctrl+Alt+F | Font library |
| Ctrl+Alt+C | Copy RichText |
| Alt+1 / Alt+2 | Focus / Expand Preview |
| Escape | Close dialog / exit focus |

บน Mac ใช้ ⌘ แทน Ctrl ตามป้ายในแอป แต่ความขัดแย้งกับ OS เป็นไปได้

## 8. เสียง และทรัพยากร
ระบบเดิมใช้ Warm Whoosh เท่านั้น โดยหา `2.mp3` ที่โฟลเดอร์เดียวกับ index หรือ `music/2.mp3`. ปรับระดับเสียง, mute, play/pause, เปิด/ปิดเพลง และ UI Sound Effects แยกกัน ค่าเริ่มต้น 10% เพลงและ 15% UI; ค่าเก่าของผู้ใช้ยังคงอยู่ เบราว์เซอร์อาจรอการโต้ตอบครั้งแรกจึงเล่นเสียงได้

**ไฟล์ MP3 ไม่รวมในชุด RC** เพราะหลักฐานสิทธิ์เผยแพร่ต่อยังไม่พร้อม อย่าอัปโหลดเพลง/ภาพ Avatar ไปสาธารณะจนยืนยันสิทธิ์ ดู THIRD-PARTY-NOTICES.md. หากไม่มีเพลง แอปยังใช้ได้และระบบจัดการข้อผิดพลาดของ audio เดิมยังอยู่

## 9. ภาษาและความเป็นส่วนตัว
English, ไทย, 日本語, 简体中文, 繁體中文, 한국어, Bahasa Indonesia, Tiếng Việt, Español, Português (Brasil), Русский, Français, Deutsch, Filipino, Bahasa Melayu. UI เดิมครบชุด 15 ภาษาที่มีอยู่และมี English fallback; เอกสารประวัติในเว็บและ Release notes เป็น EN/TH ไม่ใช่การตรวจรับรองคำแปลโดยเจ้าของภาษาทุกภาษา

ไม่มี server ฝั่งแอปหรือการเข้าสู่ระบบ ข้อมูลตัวละครเก็บ local browser. Online font requests อาจส่ง metadata เครือข่ายตามปกติไปยัง provider; ปิด online fonts หากต้องการลด request. การสำรองข้อมูลเป็นหน้าที่ผู้ใช้

## 10. Troubleshooting
| อาการ | สิ่งที่ควรทำ |
|---|---|
| Preview ว่าง | ตรวจช่อง/โหมดที่เลือก, Source markup และว่าข้อความไม่โปร่งใสทั้งหมด |
| ฟอนต์ไม่ตรง | ดูป้าย substitute, โหลด online font ได้หรือไม่, glyph coverage |
| Copy ไม่ทำงาน | ใช้ HTTPS, อนุญาต clipboard หรือคัดลอก Source ด้วยตนเอง |
| Optimize ปิด | ไม่มีการประหยัด, ข้อความไม่ถูกต้อง หรือไม่ผ่าน safe-equivalence |
| Keyboard เด้ง | ปิด Picker แล้วแตะ editor เมื่อจะพิมพ์; บันทึกรุ่น OS/browser และวิธีทำซ้ำหากยังเกิด |
| เพลงไม่เล่น | ตรวจสิทธิ์ autoplay, volume/mute, ไฟล์ 2.mp3 และ URL; อย่าใช้ไฟล์ที่ไม่มีสิทธิ์ |
| ข้อมูลหาย | หยุดแก้ไข, ดู Data recovery และ JSON backup; อย่าล้างข้อมูลเว็บซ้ำ |

## 11. GitHub Pages, rollback & release gate
ZIP นี้มี index.html และเอกสาร 4 ไฟล์ ไม่มีเพลงหรือข้อมูลตัวละครส่วนตัว ไม่มีการแก้ repo / deploy. ก่อนเผยแพร่ ให้สำรอง JSON และ index.html ปัจจุบัน, ตรวจสิทธิ์เพลงและ Avatar, ดู TEST-REPORT.md, ทดสอบบนเครื่องจริงให้ครบ แล้วจึงแทน index.html ใน branch/folder ของ Pages ด้วยตนเอง หากผ่านจึงกำหนด Stable โดยเจ้าของ

Rollback: ใช้ไฟล์ V1.0.8.2 ต้นฉบับใน Library/commit เดิม (SHA-256 `390a83f38a7dc08e4078743f6376c789522f3c5df17e01c5def7518931831eff`). การย้อนโค้ดไม่ย้อน localStorage; สำรอง JSON ก่อนสลับ ใช้ origin เดิม และตรวจตัวละครหลังสลับ

Status: RC จนกว่าจะผ่าน browser/physical device/audio/asset clearance gates. ไม่รับรองว่าไม่มีบั๊ก

**Credits:** Zitebit — Project creator / product direction; ChatGPT — AI-assisted development.
