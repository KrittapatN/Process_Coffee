# เส้นทางกาแฟไทย (Process Coffee)

เกมจำลองธุรกิจกาแฟไทยแบบหลายปี เล่นบนเว็บได้ทันที: **https://krittapatn.github.io/Process_Coffee/**

## วิธีเล่น
1. เลือกประเภทผู้เล่น: ต้นทุนน้อย (4 ไร่) ต้นทุนปานกลาง (20 ไร่) ต้นทุนมาก (80 ไร่) แต่ละแบบมีเงินทุน วงเงินกู้ แรงงานครอบครัว และเครื่องจักรต่างกัน
2. เลือกพื้นที่ปลูกจากแผนที่ประเทศไทย 18 จุด (แต่ละจุดมีความสูง ฝน ความแล้ง ค่าขนส่ง และราคาที่ดินต่างกัน) แล้วเลือกสายพันธุ์ อาราบิก้า โรบัสต้า ลิเบอริก้า เอ็กเซลซ่า
3. เลือกปลูกใหม่หรือรับช่วงสวนเดิม และระยะเวลาเกม (เลือก 3, 5, 10 ปี หรือกำหนดเองได้ 1–20 ปี)
4. ทุกปี: ดูแลแปลง (ปุ๋ย ตัดแต่งกิ่ง วัชพืช โรคและแมลง ระบบน้ำ ไม้บังร่ม) → เหตุการณ์สุ่ม → เก็บเกี่ยว → โปรเสส → ตาก → สี → คั่ว
5. ขายระหว่างทางได้หลังเก็บเกี่ยว หลังตาก และหลังสี
6. เครื่องจักรแต่ละขั้นเลือกได้ว่าจะซื้อ (จ่ายครั้งเดียว มีค่าเสื่อมและมูลค่าซาก) หรือเช่า (จ่ายทุกปีที่ใช้)

## สิ่งที่โมเดลคำนวณ
- ค่าใช้จ่ายเงินสด เงินลงทุน ค่าเสื่อม และต้นทุนแฝง (แรงงานครอบครัว ค่าเสียโอกาสที่ดินและเงินทุน)
- กระแสเงินสด กำไรทางบัญชี กำไรทางเศรษฐศาสตร์ ความมั่งคั่งสุทธิ และปีที่คืนทุน
- รหัสฤดูกาลเดียวกันให้สภาพอากาศและราคาสุ่มเหมือนกัน เหมาะกับเล่นเทียบกันในห้องเรียน

ตัวเลขทั้งหมดเป็นค่าประมาณเพื่อการเรียนรู้ ไม่ใช่ราคาตลาดจริง

## โครงสร้าง
ทุกตัวเลือกมีภาพประกอบวาดด้วย SVG ในไฟล์ ไม่ต้องโหลดรูปจากภายนอก

ไฟล์เดียว `index.html` (HTML + CSS + JavaScript ไม่มี dependency นอกจาก Google Fonts) เปิดในเบราว์เซอร์ได้เลย

## English

The game is available in Thai and English. Use the **English / ภาษาไทย** button at the top to switch, or open
https://krittapatn.github.io/Process_Coffee/?lang=en. The choice is remembered on your device.

Thai Coffee Trail is a multi-year simulation of a Thai coffee farm business. Pick a farmer type (low, medium or high
cost), choose a plot on a map of 18 real coffee sites in Thailand, plant Arabica, Robusta, Liberica or Excelsa, care for
the trees each year, face random events, then process, dry, mill and roast, buying or renting machines and selling at
any stage. Every step tracks cash costs, labour, depreciation and hidden costs. Game length can be set from 1 to 20 years.
