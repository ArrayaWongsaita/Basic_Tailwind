# 📚 Tailwind CSS Tutorial - ลำดับการสร้างและ Git Workflow

คู่มือนี้จะแนะนำการสร้างโปรเจ็ค Tailwind Tutorial ทีละขั้นตอน พร้อมฝึกใช้งาน Git

---

## 🚀 เริ่มต้นโปรเจ็ค

### 1. สร้างโปรเจ็คและ Git Repository

```bash
# สร้างโฟลเดอร์โปรเจ็ค
mkdir tailwind-tutorial
cd tailwind-tutorial

# เริ่ม Git
git init

# สร้าง .gitignore
echo "node_modules/
.DS_Store
*.log" > .gitignore

git add .gitignore
git commit -m "Initial commit: Add .gitignore"
```

---

## 📁 01 - Utility Classes (พื้นฐาน CSS Utilities)

### สร้างไฟล์

```bash
mkdir 01_utility-classes
touch 01_utility-classes/utility.html
touch 01_utility-classes/utility.css
```

### เขียนโค้ด

- สร้าง custom utility classes (margin, padding, colors, etc.)
- สร้าง HTML ที่ใช้ utility classes เหล่านั้น

### Commit

```bash
git add 01_utility-classes/
git commit -m "feat: Add 01_utility-classes - custom CSS utilities example"
```

---

## 🎨 02 - Tailwind Basic (เริ่มใช้ Tailwind)

### สร้างไฟล์

```bash
mkdir 02_tailwind-basic
touch 02_tailwind-basic/tailwind-basic.html
```

### เขียนโค้ด

- เพิ่ม Tailwind CDN
- แปลง UI จาก 01 ให้ใช้ Tailwind classes แทน custom CSS

### Commit

```bash
git add 02_tailwind-basic/
git commit -m "feat: Add 02_tailwind-basic - convert utilities to Tailwind"
```

---

## ✍️ 03 - Typography

### สร้างไฟล์

```bash
mkdir 03_typography
touch 03_typography/typography.html
```

### เขียนโค้ด

- Font size, weight, color
- Text alignment, decoration, transform
- Line height, letter spacing

### Commit

```bash
git add 03_typography/
git commit -m "feat: Add 03_typography - text styling examples"
```

---

## 🎨 04 - Colors

### สร้างไฟล์

```bash
mkdir 04_colors
touch 04_colors/colors.html
```

### เขียนโค้ด

- Text colors, background colors
- Color shades (50-900)
- Border colors, opacity, hover states

### Commit

```bash
git add 04_colors/
git commit -m "feat: Add 04_colors - color system examples"
```

---

## 📍 05 - Position

### สร้างไฟล์

```bash
mkdir 05_position
touch 05_position/position.html
```

### เขียนโค้ด

- static, relative, absolute, fixed, sticky
- z-index, inset, top/right/bottom/left

### Commit

```bash
git add 05_position/
git commit -m "feat: Add 05_position - positioning examples"
```

---

## 📦 06 - Flexbox

### สร้างไฟล์

```bash
mkdir 06_flexbox
touch 06_flexbox/flexbox.html
```

### เขียนโค้ด

- flex direction, justify-content, align-items
- gap, flex-wrap, flex-grow/shrink

### Commit

```bash
git add 06_flexbox/
git commit -m "feat: Add 06_flexbox - flexbox layout examples"
```

---

## 🗂️ 08 - Grid

### สร้างไฟล์

```bash
mkdir 08_grid
touch 08_grid/grid.html
```

### เขียนโค้ด

- grid-cols, grid-rows
- col-span, row-span
- gap, responsive grid

### Commit

```bash
git add 08_grid/
git commit -m "feat: Add 08_grid - CSS grid layout examples"
```

---

## ✨ 09 - Animation

### สร้างไฟล์

```bash
mkdir 09_animation
touch 09_animation/animation.html
```

### เขียนโค้ด

- animate-spin, bounce, pulse, ping
- transitions, transforms
- hover effects

### Commit

```bash
git add 09_animation/
git commit -m "feat: Add 09_animation - animation and transition examples"
```

---

## ⚙️ 10 - Config (Tailwind v4)

### สร้างไฟล์

```bash
mkdir 10_config
touch 10_config/01_import-theme.html
touch 10_config/02_colors.html
touch 10_config/03_typography.html
touch 10_config/04_spacing.html
touch 10_config/05_layer-base.html
touch 10_config/06_layer-components.html
touch 10_config/07_layer-utilities.html
```

### เขียนโค้ด

- @theme directive
- @layer base, components, utilities
- Custom configuration in CSS

### Commit แยกเป็น 2 ครั้ง

```bash
# Commit 1: Theme and basic config
git add 10_config/01_import-theme.html 10_config/02_colors.html 10_config/03_typography.html 10_config/04_spacing.html
git commit -m "feat: Add 10_config - @theme and basic configuration"

# Commit 2: Layer examples
git add 10_config/05_layer-base.html 10_config/06_layer-components.html 10_config/07_layer-utilities.html
git commit -m "feat: Add 10_config - @layer examples (base, components, utilities)"
```

---

## 📱 11 - Responsive Design

### สร้างไฟล์

```bash
mkdir 11_responsive
touch 11_responsive/responsive.html
```

### เขียนโค้ด

- Breakpoints (sm, md, lg, xl, 2xl)
- Responsive text, grid, flexbox
- Hide/show elements
- Mobile-first approach

### Commit

```bash
git add 11_responsive/
git commit -m "feat: Add 11_responsive - responsive design patterns"
```

---

## 🚀 12 - Tailwind Advantages

### สร้างไฟล์

```bash
mkdir 12_tailwind-advantages
touch 12_tailwind-advantages/advantages.html
```

### เขียนโค้ด

- เปรียบเทียบ CSS vs Tailwind
- Hover states, Dark mode, Flexbox/Grid
- Animation, Group hover, Arbitrary values
- Pseudo elements, Gradients, Space between

### Commit

```bash
git add 12_tailwind-advantages/
git commit -m "feat: Add 12_tailwind-advantages - CSS vs Tailwind comparison"
```

---

## 📝 13 - Forms & Input

### สร้างไฟล์

```bash
mkdir 13_forms
touch 13_forms/forms.html
```

### เขียนโค้ด

- Text input, email, password, textarea
- Select dropdown, checkbox, radio
- Input with icons, range slider
- File upload, complete form example

### Commit

```bash
git add 13_forms/
git commit -m "feat: Add 13_forms - form elements and validation styles"
```

---

## 🏠 สร้าง Index (Navigation Page)

### สร้างไฟล์

```bash
touch index.html
mkdir -p public/images
# วาง icon.png ใน public/images/
```

### เขียนโค้ด

- สร้างหน้า landing page
- Card links ไปยังทุกบทเรียน
- Responsive grid layout
- Gradient background

### Commit

```bash
git add index.html public/
git commit -m "feat: Add index.html - main navigation page with card links"
```

---

## 🔧 เพิ่ม Tailwind Config

### สร้างไฟล์

```bash
touch tailwind.config.js
```

### เขียนโค้ด

- กำหนด content paths
- Custom colors (primary, secondary)
- Custom fonts, spacing
- Custom animations

### Commit

```bash
git add tailwind.config.js
git commit -m "chore: Add tailwind.config.js - custom configuration"
```

---

## 🎯 ปรับปรุงและ Refactor

### Update 1: เพิ่ม Back Button

```bash
# แก้ไขทุกไฟล์ HTML เพิ่มปุ่มกลับหน้า index
git add .
git commit -m "feat: Add back button to all pages"
```

### Update 2: เพิ่ม Navigation ใน Config Folder

```bash
# แก้ไข 10_config/*.html เพิ่ม back/next buttons
git add 10_config/
git commit -m "feat: Add sequential navigation to config tutorials"
```

### Update 3: เพิ่ม Highlight.js

```bash
# เพิ่ม syntax highlighting สำหรับ code examples
git add .
git commit -m "feat: Add Highlight.js for code syntax highlighting"
```

### Update 4: แปลง External CSS เป็น Internal

```bash
# ย้าย CSS เข้าไปใน <style> tag
git add 10_config/
git commit -m "refactor: Convert external CSS to internal styles in config folder"
```

---

## 📋 Documentation

### สร้างไฟล์

```bash
touch README.md
touch PROJECT_STEPS.md
```

### Commit

```bash
git add README.md PROJECT_STEPS.md
git commit -m "docs: Add README and project setup guide"
```

---

## 🎓 Git Best Practices ที่ใช้ในโปรเจ็คนี้

### Commit Message Convention

```
feat: เพิ่มฟีเจอร์ใหม่
fix: แก้ไขบั๊ก
docs: เพิ่ม/แก้ไขเอกสาร
style: จัด format โค้ด (ไม่เปลี่ยนการทำงาน)
refactor: ปรับโครงสร้างโค้ด (ไม่เปลี่ยนการทำงาน)
chore: งานอื่นๆ (config, dependencies)
```

### การ Commit ที่ดี

✅ **ควรทำ:**

- Commit เล็กๆ บ่อยๆ
- 1 Commit = 1 เรื่อง
- เขียน commit message ที่ชัดเจน
- Commit เมื่อฟีเจอร์ใช้งานได้

❌ **ไม่ควรทำ:**

- Commit ไฟล์ใหญ่มากๆ พร้อมกัน
- Commit message แบบ "update", "fix"
- Commit โค้ดที่ยังใช้งานไม่ได้

---

## 🔄 คำสั่ง Git ที่ใช้บ่อย

### ตรวจสอบสถานะ

```bash
git status              # ดูไฟล์ที่เปลี่ยนแปลง
git log                 # ดูประวัติ commit
git log --oneline       # ดูประวัติแบบย่อ
git diff                # ดูการเปลี่ยนแปลงในไฟล์
```

### Staging และ Commit

```bash
git add <file>          # เพิ่มไฟล์เข้า staging
git add .               # เพิ่มทุกไฟล์เข้า staging
git commit -m "message" # Commit พร้อม message
git commit -am "msg"    # Add และ commit พร้อมกัน (tracked files)
```

### Branch (ถ้าต้องการ)

```bash
git branch              # ดู branch ทั้งหมด
git branch <name>       # สร้าง branch ใหม่
git checkout <name>     # เปลี่ยน branch
git checkout -b <name>  # สร้างและเปลี่ยน branch
git merge <branch>      # รวม branch
```

### Undo Changes

```bash
git restore <file>      # ยกเลิกการเปลี่ยนแปลงในไฟล์
git restore --staged <file>  # เอาไฟล์ออกจาก staging
git reset HEAD~1        # ยกเลิก commit ล่าสุด (เก็บการเปลี่ยนแปลง)
git reset --hard HEAD~1 # ยกเลิก commit ล่าสุด (ลบการเปลี่ยนแปลง)
```

---

## 📊 ลำดับ Commit ที่แนะนำ (Summary)

```
1. Initial commit: Add .gitignore
2. feat: Add 01_utility-classes
3. feat: Add 02_tailwind-basic
4. feat: Add 03_typography
5. feat: Add 04_colors
6. feat: Add 05_position
7. feat: Add 06_flexbox
8. feat: Add 08_grid
9. feat: Add 09_animation
10. feat: Add 10_config - @theme and basic configuration
11. feat: Add 10_config - @layer examples
12. feat: Add 11_responsive
13. feat: Add 12_tailwind-advantages
14. feat: Add 13_forms
15. feat: Add index.html - main navigation
16. chore: Add tailwind.config.js
17. feat: Add back button to all pages
18. feat: Add sequential navigation to config
19. feat: Add Highlight.js for code syntax
20. refactor: Convert to internal styles
21. docs: Add README and project guide
```

---

## 💡 Tips สำหรับการฝึกใช้ Git

1. **สร้าง Repository บน GitHub**

   ```bash
   git remote add origin <your-repo-url>
   git push -u origin main
   ```

2. **ลองทำผิดและแก้ไข**

   - ลอง commit ผิด แล้วใช้ `git reset`
   - ลอง conflict แล้วแก้

3. **ใช้ Branch**

   - สร้าง branch `feature/new-lesson` สำหรับบทเรียนใหม่
   - Merge กลับเข้า main เมื่อเสร็จ

4. **เขียน README ที่ดี**

   - อธิบายโปรเจ็ค
   - วิธีการรัน
   - Screenshots

5. **Tag Version**
   ```bash
   git tag -a v1.0 -m "Complete all 13 lessons"
   git push origin v1.0
   ```

---

## 🎯 เป้าหมายการเรียนรู้

หลังจากทำตามคู่มือนี้ คุณจะได้:

✅ เข้าใจ Git workflow พื้นฐาน
✅ รู้วิธีเขียน commit message ที่ดี
✅ ฝึกการแบ่งงานเป็น commits เล็กๆ
✅ มีโปรเจ็ค Tailwind CSS ครบถ้วน
✅ Portfolio piece สำหรับเรียนรู้ Tailwind
✅ ฝึกการจัดโครงสร้างโปรเจ็ค

---

## 🚀 Next Steps

1. Push โปรเจ็คขึ้น GitHub
2. เพิ่ม GitHub Pages สำหรับ demo
3. สร้างบทเรียนเพิ่มเติม (Components, Real Projects)
4. แชร์โปรเจ็คให้เพื่อนๆ เรียนรู้
5. ปรับปรุงและเพิ่มฟีเจอร์ใหม่ๆ

---

**Happy Coding! 🎉**
