<!-- ESP8266 + TCA9548A + BH1750FVI -->

# การใช้งาน BH1750FVI ผ่าน I2C TCA9548A

## 1. ลำดับแรกการ #include ประกาศตัวแปร

```cpp
#include <Wire.h> // #include <Wire.h> → ใช้ไลบรารี I²C สำหรับสื่อสารผ่านขา SDA/SCL
#include <BH1750.h> // #include <BH1750.h> → ไลบรารีของเซ็นเซอร์ BH1750 (วัดค่าแสง)
#define TCA_ADDR 0x70 // #define TCA_ADDR 0x70 → ที่อยู่ของบอร์ดขยาย TCA9548A
BH1750 bh; // สร้างออบเจกต์ไว้เรียกใช้งานเซ็นเซอร์
```

## 2. ฟังก์ชันเลือกช่อง tcaSelect(channel)

```cpp
void tcaSelect(uint8_t channel) {
  if (channel > 7) return;
  Wire.beginTransmission(TCA_ADDR); // Wire.beginTransmission(TCA_ADDR) → เริ่มส่งคำสั่งไปยัง TCA9548A
  Wire.write(1 << channel); // Wire.write(1 << channel) → เขียนบิตให้เลือกช่อง (เช่น channel=2 → 00000100)
  Wire.endTransmission(); // Wire.endTransmission() → ส่งคำสั่งออกจริง
  delay(5); // เว้นเวลาให้บอร์ดเปลี่ยนช่องเสร็จก่อนใช้งาน
}
```

## 3. 🔧 3. setup() ทำงานครั้งเดียวตอนเริ่มเปิดเครื่อง

```cpp
Serial.begin(115200); // เปิด Serial สำหรับพิมพ์ผลที่ความเร็ว 115200 bps
Wire.begin(4, 5); // เริ่มต้น I²C โดยกำหนดขา SDA=GPIO4(D2) และ SCL=GPIO5(D1)
```

```cpp
for (uint8_t ch = 0; ch < 4; ch++) { // ลูปตรวจช่อง 0–3
  tcaSelect(ch); // เรียก tcaSelect(ch) เพื่อเปิดช่องนั้น
  Wire.beginTransmission(0x23); // ส่งคำสั่ง I²C ไปยังที่อยู่ 0x23 (ของ BH1750) เพื่อตรวจว่ามีอุปกรณ์ตอบไหม
  byte err = Wire.endTransmission(); // ผลลัพธ์เก็บใน err
```

| ค่า `err` | ความหมาย        |
| --------- | --------------- |
| 0         | ตอบกลับปกติ     |
| 2         | ไม่มีอุปกรณ์ตอบ |
| 4         | ขาดการเชื่อมต่อ |

## ถ้ามีการตอบกลับ ก็เริ่มต้นเซ็นเซอร์ BH1750

> bh.begin(BH1750::CONTINUOUS_HIGH_RES_MODE, 0x23, &Wire) → เปิดโหมดอ่านค่าแสงต่อเนื่อง ความละเอียดสูง ที่อยู่ 0x23 ผ่านบัส Wire (I²C)

```cpp
if (err == 0) {
  if (bh.begin(...)) { ... }
}
```
## 🔁 4. loop()

วนซ้ำตลอด อ่านค่าแสงจากทุกช่อง

```cpp
for (uint8_t ch = 0; ch < 4; ch++) {
  tcaSelect(ch);
  Wire.beginTransmission(0x23);
  byte err = Wire.endTransmission();
```

> เปลี่ยนช่องของ TCA ทีละช่อง

> ตรวจว่าช่องนั้นมี BH1750 ตอบไหม

```cpp
if (err == 0) {
  float lux = bh.readLightLevel();
  Serial.print("ช่อง "); Serial.print(ch);
  Serial.print(": "); Serial.print(lux, 2);
  Serial.println(" lx");
}
```

> ถ้ามีอุปกรณ์ตอบ → อ่านค่าความสว่างด้วย readLightLevel() (หน่วย lux)

> พิมพ์ค่าออก Serial Monitor

## 🧠 5. กระบวนการทำงานโดยรวม (Process Flow)

```markdown
ESP8266 (Wire.begin)
       │
       ├─> ส่งคำสั่งเลือกช่องไป TCA9548A
       │
       ├─> ช่องที่เลือกเชื่อมต่อไปยัง BH1750 ตัวใดตัวหนึ่ง
       │
       ├─> ส่งคำสั่งอ่านค่าแสงผ่าน I²C
       │
       ├─> BH1750 วัดและตอบค่ากลับ (lux)
       │
       └─> แสดงผลใน Serial Monitor
```

# 📘 สรุปสั้น

| ส่วน          | หน้าที่                              |
| ------------- | ------------------------------------ |
| `#include`    | โหลดไลบรารี I²C และ BH1750           |
| `TCA_ADDR`    | กำหนดที่อยู่บอร์ดขยาย                |
| `tcaSelect()` | เปลี่ยนช่องของ TCA9548A              |
| `setup()`     | ตรวจอุปกรณ์ทุกช่องและเริ่มต้น BH1750 |
| `loop()`      | อ่านค่าความสว่างจากทุกช่อง วนเรื่อยๆ |

# Flow Diagram

```cpp
┌────────────────────────┐
│   เริ่มต้น (Start)     │
└────────────┬───────────┘
             │
             ▼
  ┌───────────────────────────┐
  │ Serial.begin(115200)      │
  │ Wire.begin(4,5)           │
  └────────────┬──────────────┘
               │
               ▼
  ┌───────────────────────────┐
  │ Loop ตรวจช่อง 0 ถึง 3    │
  └────────────┬──────────────┘
               │
    ┌──────────▼──────────┐
    │ tcaSelect(channel)  │ ← ส่งคำสั่งเลือกช่องที่ TCA9548A
    └──────────┬──────────┘
               │
               ▼
  ┌───────────────────────────┐
  │ ส่งสัญญาณตรวจอุปกรณ์    │
  │ Wire.beginTransmission(0x23) │
  │ err = Wire.endTransmission() │
  └────────────┬──────────────┘
               │
    ┌──────────▼──────────┐
    │ err == 0 ?          │
    └──────────┬──────────┘
       Yes     │      No
       │       │
       ▼       ▼
┌─────────────────────────┐     ┌───────────────────────────┐
│ bh.begin(...) เริ่ม BH1750 │     │ แสดงผล ❌ ไม่พบอุปกรณ์   │
│ แสดงผล ✅ เริ่มสำเร็จ       │     └───────────────────────────┘
└─────────────────────────┘
               │
               ▼
    ┌────────────────────────┐
    │     loop() เริ่มทำงาน   │
    └──────────┬─────────────┘
               │
  ┌────────────▼──────────────┐
  │ ลูปอ่านค่า channel 0–3   │
  │ tcaSelect(ch)             │
  │ ตรวจอุปกรณ์ (err=0?)     │
  └────────────┬──────────────┘
       Yes     │      No
       │       │
       ▼       ▼
┌──────────────────────────┐  ┌──────────────────────────┐
│ lux = bh.readLightLevel() │  │ แสดง “ไม่มีอุปกรณ์ตอบ” │
│ แสดงผล “ช่อง X: lux lx”   │  └──────────────────────────┘
└──────────────────────────┘
               │
               ▼
  ┌──────────────────────────┐
  │ รอ 1 วินาที แล้ววนซ้ำ  │
  └──────────────────────────┘
```

# โค้ดทั้งหมด 

```cpp
#include <Wire.h>
#include <BH1750.h>

#define TCA_ADDR 0x70
BH1750 bh;

void tcaSelect(uint8_t channel) {
  if (channel > 7) return;
  Wire.beginTransmission(TCA_ADDR);
  Wire.write(1 << channel);
  Wire.endTransmission();
  delay(5);
}

void setup() {
  Serial.begin(115200);
  Wire.begin(4, 5);  // SDA = D2(GPIO4), SCL = D1(GPIO5)
  Serial.println("\nเริ่มต้นระบบ TCA9548A + BH1750 ตรวจทุกช่อง...");

  // ตรวจสอบแต่ละช่องว่ามีอุปกรณ์ตอบไหม
  for (uint8_t ch = 0; ch < 4; ch++) {
    tcaSelect(ch);
    Wire.beginTransmission(0x23);
    byte err = Wire.endTransmission();

    Serial.print("ตรวจช่อง ");
    Serial.print(ch);
    Serial.print(" → ");

    if (err == 0) {
      Serial.println("พบ BH1750 ตอบกลับ (ที่อยู่ 0x23)");
      if (bh.begin(BH1750::CONTINUOUS_HIGH_RES_MODE, 0x23, &Wire)) {
        Serial.println("    ✅ เริ่มต้นเซนเซอร์สำเร็จ");
      } else {
        Serial.println("    ⚠️ เริ่มต้นเซนเซอร์ไม่สำเร็จ");
      }
    } else {
      Serial.print("❌ ไม่พบอุปกรณ์ (code ");
      Serial.print(err);
      Serial.println(")");
    }
    delay(150);
  }
}

void loop() {
  Serial.println("\nอ่านค่าความสว่าง (lux):");

  for (uint8_t ch = 0; ch < 4; ch++) {
    tcaSelect(ch);

    Wire.beginTransmission(0x23);
    byte err = Wire.endTransmission();

    if (err == 0) {
      float lux = bh.readLightLevel();
      Serial.print("ช่อง ");
      Serial.print(ch);
      Serial.print(": ");
      Serial.print(lux, 2);
      Serial.println(" lx");
    } else {
      Serial.print("ช่อง ");
      Serial.print(ch);
      Serial.println(": ❌ ไม่มีอุปกรณ์ตอบกลับ");
    }

    delay(150);
  }

  Serial.println("---------------------------");
  delay(1000);
}
```
