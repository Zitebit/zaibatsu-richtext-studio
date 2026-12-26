# Changelog — Zaibatsu RichText Studio

ประวัติจาก V0.1 จนถึง V1.1.0 ตามข้อมูลรุ่นที่มีอยู่ใน V1.0.8.2 และบทสนทนาการพัฒนา ไม่เติมรายการหรือวันที่ที่ไม่มีหลักฐาน ชื่อรุ่นที่ข้ามเลขไม่ได้อนุมานว่าเป็นรุ่นเผยแพร่ รายการรุ่นเก่าเป็นบันทึกการเปลี่ยนแปลง ไม่ใช่การยืนยันว่าทุกฟีเจอร์เคยผ่าน QA ในรุ่นนั้น

## V1.1.0 — Final Stable Release (RC)

- ตรวจสอบความเสถียรและเอกสาร คงพื้นที่ทำงาน การโฟกัส และตัวอย่างฟอนต์มือถือของ V1.0.8.2 เป็น Release Candidate รอการทดสอบเครื่องจริงและสิทธิ์ทรัพยากร
- Release audit and documentation; retains the V1.0.8.2 workspace, keyboard focus, and mobile font preview. Release candidate pending physical device testing and asset permissions.
- **Improved:** Guide, Changelog, Credits
- เพิ่มคู่มือ Mobile editing 15 ภาษาและประกาศสถานะ RC ใน About; เพิ่มเอกสาร README, CHANGELOG, TEST-REPORT และ THIRD-PARTY-NOTICES. ไม่เพิ่มฟีเจอร์ใหญ่
- คง CSS, Avatar, ระบบเสียง, editor, preview renderer, mobile picker/selection และ storage schema จาก V1.0.8.2
- ยังไม่ประกาศ Stable เนื่องจาก browser/device และสิทธิ์ทรัพยากรยังไม่ผ่านเกณฑ์

## V1.0.8.2 — Mobile Font Picker & Visibility Hotfix

- ตัวเลือกฟอนต์บนจอสัมผัสอยู่ด้านล่าง พร้อมตัวอย่างข้อความที่เลือกจริง และซ่อนแถบเครื่องมือลอยชั่วคราว
- Touch font picker docks to the bottom of the visual viewport with a live RichText selection preview and temporarily hidden floating toolbar.
- **Fixed:** Font library, Toolbar
- **Improved:** Preview

## V1.0.8.1 — Mobile Keyboard & Focus Hotfix

- การจัดรูปแบบบนจอสัมผัสรักษาช่วงข้อความโดยไม่คืนโฟกัสให้ช่องพิมพ์ เปิดแป้นพิมพ์เมื่อผู้ใช้ต้องการพิมพ์
- Touch formatting keeps a detached selection without refocusing the editor. Intentional typing remains available.
- **Fixed:** Font library, Toolbar, Selection

## V1.0.8 — Final Polish & Quality Assurance

- ตัวอย่างฟอนต์พร้อมสถานะฟอนต์ทดแทน โหลดเฉพาะรายการที่มองเห็น รายการโปรด คีย์บอร์ด และขนาดแถวคงที่ รวมงาน V1.0.7
- Font samples with truthful fallback labels, visible-row loading, favorites, keyboard access and fixed-size rows. Includes the V1.0.7 font-picker work.
- **Improved:** Font library, Toolbar, Tooltips
- **Fixed:** Favorites

## V1.0.6.7 — Floating Toolbar Stability

- ล็อกตำแหน่งแถบเมื่อปรับข้อความ ปุ่มขนาดคงที่ ลดการแจ้งเตือนและอัปเดตเฉพาะตัวแก้ไข
- Stable selection-edit position, fixed size buttons, quieter feedback and direct editor updates.
- **Fixed:** Toolbar, Size
- **Improved:** Font library

## V1.0.6.6 — Continuous Formatting & Font Picker

- เลือกฟอนต์ต่อเนื่อง ซิงก์ค่ารูปแบบ และรักษาข้อความที่เลือกหลังแก้ไข
- Persistent font list, synchronized formatting controls and restored selection after edits.
- **Improved:** Font library, Toolbar
- **Fixed:** Size

## V1.0.6.5 — Color Picker Recovery & Stability

- ปุ่มเลือกสีเดียวต่อแถบ เปิดปิดได้และรักษาข้อความที่เลือก
- Single color trigger, anchored toggle, and selection-safe apply.
- **Fixed:** Color picker, Toolbar

## V1.0.6.2 — Toolbar & Color Optimization

- ปรับแถบเครื่องมือแบบไอคอนลอย กำหนดขนาดเอง ประวัติสีทรงกลม และลดไบต์สีข้อความกับขอบแบบ Short Hex
- Borderless tools, custom font sizes, circular color history and verified short hex savings for text and stroke.
- **Improved:** Toolbar, Color picker, Optimize
- **Fixed:** Size, Advanced formatting

## V1.0.6.1 — UI Regression Hotfix

- แก้การเริ่มต้น UI และแยกเครื่องมือตกแต่งออกจากระบบหลัก
- Restored startup order and isolated optional formatting tools from the main workspace.
- **Fixed:** Workspace, Preview
- **Improved:** Advanced formatting, Optimize

## V1.0.6 — Advanced Formatting & Optimization

- แยกขอบและความโปร่งใสของตัวอักษร เลือกสี HSV/RGB/Hex แก้ Stroke ซ้อน และตรวจการลด Bytes
- Separate stroke and text opacity, HSV/RGB/Hex picker, selection-safe formatting, and confirmed byte savings.
- **Improved:** Advanced formatting, Optimize
- **Added:** Text transparency, Stroke transparency
- **Fixed:** Stroke, Tooltips

## V1.0.5 — Icon & UI Consistency Hotfix

- ไอคอนเฉพาะคำสั่ง แถบเครื่องมือสอดคล้องกัน เว้นระยะ 8 px และแปล Tooltip
- Distinct command icons, consistent formatting controls, responsive 8 px spacing and translated tooltips.
- **Improved:** Advanced tools, Quick toolbar, Font library
- **Fixed:** Tooltips, Workspace

## V1.0.4 — Final Experience Polish

- ตั้งค่าขนาดคงที่ คู่มือละเอียด เลือกสีใน Preset แก้ระยะ และเครดิต
- Stable settings, detailed guides, preset HSV/RGB/Hex, distance scaling and credits.
- **Improved:** Settings, Guide, Changelog
- **Added:** Color picker, Credits
- **Fixed:** Distance, Tooltips

## V1.0.3 — UI Polish & Refinement

- Canvas คมชัด ตั้งค่าแบ่งหมวด เหลือ Warm Whoosh เมนูคลิกขวาและเสียง UI
- High-DPI Canvas, categorized settings, Warm Whoosh only, new context menu and effects.
- **Improved:** Preview, Settings, My characters, Presets, Advanced tools
- **Added:** UI Sound Effects
- **Removed:** Next track

## V1.0.2 — Audio Playback Hotfix

- แก้สถานะเล่นเพลง เส้นทาง MP3 การลองใหม่และหยุด/เล่นต่อ
- Fixed playback state, media path fallback, retry and pause/resume.
- **Fixed:** Play, Pause, Volume

## V1.0.1 — Music & UI patch

- เพิ่มเพลงสองเพลงและระดับเสียง พร้อมเก็บรายละเอียดหน้าหลัก
- Added two music tracks with independent volume control; maintained the main workspace.
- **Added:** Background music, Volume
- **Fixed:** Workspace

## V1.0 — The Global Studio Update

- พื้นที่ทำงาน Desktop/Mobile ใหม่ ธีมมืด/สว่าง แจ้งเตือน คำสั่ง และ 15 ภาษา
- New desktop/mobile workspace, dark/light themes, notifications, command palette, 15 languages.
- **Added:** Commands, Notifications, Shortcuts, Guide, Language
- **Improved:** Workspace, Font library

## V0.9 — Stability & recovery

- เพิ่มจุดกู้คืน การตรวจประสิทธิภาพ และปรับ Preview โดยคงรูปแบบข้อมูล
- Local checkpoints, recovery and performance work; retained data formats.
- **Added:** Data recovery, Performance diagnostics
- **Improved:** Preview

## V0.8 — Font library

- ปรับการโหลดฟอนต์ ฟอนต์สำรอง ตรวจความเข้ากันได้และนำเข้าฟอนต์
- Font loading, offline fallbacks, compatibility and font import.
- **Added:** Font library, Import font file, Favorites
- **Improved:** Preview

## V0.7 — Advanced RichText Editing

- ไล่สี หลายสี ประวัติสี ฟอนต์โปรด และ Undo/Redo ขั้นสูง
- Gradient and multicolor, color history, font favorites, advanced undo/redo.
- **Added:** Gradient, Multi-color segments, Format painter, Find & replace, Inspector, Paste cleaner, Undo, Redo

## V0.6 — Character & preset tools

- จัดการตัวละคร รูปแบบที่บันทึกเอง และสำรอง/นำเข้า
- Character workspaces, custom styles and backup/import tools.
- **Added:** My characters, Presets, Import & export

## V0.5.3 — Preview refinement

- ปรับตำแหน่งและขนาด Avatar และทดลองเงาชื่อ
- Adjusted preview avatar position and size; continued name shading experiments.
- **Improved:** Avatar, Overhead

## V0.5.2 — Default avatar

- ฝังภาพ Avatar โปร่งใสที่ผู้ใช้ส่ง
- Embedded the user-provided transparent avatar image.
- **Improved:** Avatar

## V0.5.1 — Profile & overhead

- Profile แสดง Name/Biography; Overhead แสดง Name/Traits
- Profile shows Name and Biography; overhead shows Name and Traits.
- **Improved:** Profile, Overhead

## V0.5 — Preview controls

- โหมดตัวอย่าง ตั้งค่าการจำลอง และเปรียบเทียบ
- Preview modes, simulation controls and comparison.
- **Added:** Single, Profile, Overhead, Compare, Expand, Distance

## V0.4 — Preview & editing polish

- ปรับปรุงตัวอย่างและตัวแก้ไขต่อเนื่อง
- Continued preview and editing improvements.
- **Improved:** Preview, Editor

## V0.3.5 — Motion polish

- ปรับแอนิเมชัน UI
- Introduced interface motion refinements.
- **Improved:** Animations, Settings

## V0.3.4 — Settings spacing

- ลดพื้นที่ว่างที่ไม่จำเป็น
- Reduced empty layout space.
- **Fixed:** Settings

## V0.3.3 — Toolbar & settings

- ปรับแถบเครื่องมือลอยและหน้าต่างตั้งค่า
- Refined the floating toolbar and settings panel.
- **Improved:** Quick toolbar, Settings

## V0.3.2 — Selection formatting

- ปรับตำแหน่งเครื่องมือคลุมข้อความและตัวอย่าง
- Improved selection toolbar placement and preview behavior.
- **Improved:** Quick toolbar, Preview

## V0.3.1 — Font preview

- แก้การเปลี่ยนฟอนต์ใน Preview
- Improved preview response when changing fonts.
- **Fixed:** Font, Preview

## V0.3 — Visual redesign

- ปรับธีมมืดและความแตกต่างของสีแถบไบต์
- Refined dark palette and byte-bar distinction.
- **Improved:** Theme, Editor, Language

## V0.2 — UI & localization

- ปรับหน้าตาและภาษาในช่วงต้น
- Early visual and language refinements.
- **Improved:** Workspace, Language

## V0.1 — Initial editor

- ตัวแก้ RichText รุ่นแรก ขีดจำกัดช่อง ตัวอย่างและการจัดรูปแบบ
- Initial RichText editor with field limits, preview and formatting.
- **Added:** Editor, Preview, Byte limit, Font, Color

