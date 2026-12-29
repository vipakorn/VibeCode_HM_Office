# โค้ดตั้งต้นสำหรับระบบเล็ก ๆ ของสำนักงาน

ใช้เมื่ออยากได้ระบบรุ่นแรกเร็ว ๆ หรือโค้ดจาก AI ยังไม่ทำงาน แก้เฉพาะส่วน `CONFIG` ด้านบนของ `Code.gs` ก็เปลี่ยนเป็นระบบของงานคุณได้

**ทำอะไรได้:** กรอกและบันทึกลง Google Sheet ออกเลขที่อัตโนมัติ ตรวจช่องที่ต้องกรอก แสดง 10 รายการล่าสุด ค้นหา และให้เจ้าหน้าที่เปลี่ยนสถานะจากรายการเลือกในชีต

**ยังทำไม่ได้:** ตรวจเวลาจองซ้อน ตัดสต็อก แนบไฟล์ และส่งอีเมล ส่วนเหล่านี้ให้สั่ง AI เพิ่มภายหลัง

> [!WARNING]
> ใช้ข้อมูลสมมติระหว่างอบรม และอย่าเพิ่มช่องที่เก็บเลขบัตรประชาชน เลขบัญชี เกรด หรือข้อมูลสุขภาพ

## วิธีติดตั้ง

1. สร้าง Google Sheet ใหม่ แล้วเปิด **Extensions > Apps Script**
2. ลบของเดิมใน `Code.gs` แล้ววางโค้ด [Code.gs](#codegs)
3. เปลี่ยน `CONFIG` เป็นระบบของคุณ เลือกจาก[ตัวอย่างด้านล่าง](#ตัวอย่าง-config)ได้
4. กด **+** ข้าง Files เลือก **HTML** ตั้งชื่อ `Index` แล้ววางโค้ด [Index.html](#indexhtml)
5. บันทึกทั้งสองไฟล์
6. ในช่องเลือกฟังก์ชันข้างปุ่ม **Debug** เลือก **`setup`** แล้วกด **Run** และอนุญาตสิทธิ์
7. เปิด **Deploy > Test deployments** เลือก **Web app** แล้วลองบันทึก 1 รายการ

## แก้ CONFIG อย่างไร

| ค่า | ความหมาย |
| --- | --- |
| `title` | ชื่อระบบที่แสดงบนหน้าเว็บ |
| `sheetName` | ชื่อแท็บที่เก็บข้อมูล |
| `idPrefix` | ตัวอักษรนำหน้าเลขที่ เช่น `IN` จะได้ `IN0001` |
| `showList` | `true` ทุกคนที่เข้าระบบเห็นรายการ `false` ส่งเรื่องได้แต่ไม่เห็นรายการ |
| `statuses` | สถานะทั้งหมด ตัวแรกคือสถานะเริ่มต้น |
| `fields` | ช่องที่ผู้ใช้กรอก |

แต่ละช่องใน `fields` มี `key` (ชื่อคอลัมน์ภาษาอังกฤษ ไม่เว้นวรรค ไม่ซ้ำกัน) `label` (ชื่อที่ผู้ใช้เห็น) `type` และ `required`

ชนิดของช่อง: `text` ข้อความสั้น, `textarea` ข้อความยาว, `number` ตัวเลขมากกว่า 0, `date` วันที่, `select` รายการเลือก (ต้องมี `options`)

ถ้าเปลี่ยน `fields` หลังจากมีชีตแล้ว ให้เปลี่ยนชื่อแท็บเดิมเก็บไว้ แล้วรัน `setup` ใหม่

## ตัวอย่าง CONFIG

คัดลอกทั้งก้อนไปวางแทน `CONFIG` เดิม

<details>
<summary>งานสารบรรณ: ทะเบียนหนังสือรับ</summary>

```javascript
const CONFIG = {
  title: 'ทะเบียนหนังสือรับ',
  sheetName: 'Records',
  idPrefix: 'IN',
  showList: true,
  statuses: ['รับเรื่อง', 'เสนอแล้ว', 'ส่งต่อแล้ว', 'เสร็จสิ้น'],
  fields: [
    { key: 'DocNo', label: 'เลขที่หนังสือ', type: 'text', required: true },
    { key: 'DocDate', label: 'ลงวันที่', type: 'date', required: true },
    { key: 'FromUnit', label: 'จากหน่วยงาน', type: 'text', required: true },
    { key: 'Subject', label: 'เรื่อง', type: 'textarea', required: true },
    { key: 'Urgency', label: 'ความเร่งด่วน', type: 'select', options: ['ปกติ', 'ด่วน', 'ด่วนที่สุด'], required: true }
  ]
};
```

ใช้ติดตามภายในหน่วยงาน ไม่ใช้แทนระบบสารบรรณของมหาวิทยาลัย และห้ามบันทึกหนังสือลับ

</details>

<details>
<summary>งานพัสดุ: ขอเบิกวัสดุสำนักงาน</summary>

```javascript
const CONFIG = {
  title: 'ขอเบิกวัสดุสำนักงาน',
  sheetName: 'Records',
  idPrefix: 'SP',
  showList: true,
  statuses: ['รอพิจารณา', 'อนุมัติ', 'จ่ายแล้ว', 'ไม่อนุมัติ'],
  fields: [
    { key: 'Unit', label: 'หน่วยงานที่ขอเบิก', type: 'text', required: true },
    { key: 'Item', label: 'รายการวัสดุ', type: 'text', required: true },
    { key: 'Quantity', label: 'จำนวน', type: 'number', required: true },
    { key: 'CountUnit', label: 'หน่วยนับ', type: 'text', required: true },
    { key: 'NeedDate', label: 'วันที่ต้องการใช้', type: 'date', required: true },
    { key: 'Note', label: 'หมายเหตุ', type: 'textarea', required: false }
  ]
};
```

</details>

<details>
<summary>งานการเงิน: ติดตามเอกสารเบิกจ่าย</summary>

```javascript
const CONFIG = {
  title: 'ติดตามเอกสารเบิกจ่าย',
  sheetName: 'Records',
  idPrefix: 'FN',
  showList: true,
  statuses: ['รับเอกสาร', 'กำลังตรวจสอบ', 'ส่งคืนแก้ไข', 'ส่งเบิกแล้ว'],
  fields: [
    { key: 'RefNo', label: 'เลขที่อ้างอิง', type: 'text', required: true },
    { key: 'DocType', label: 'ประเภทเอกสาร', type: 'select', options: ['ค่าวัสดุ', 'ค่าเดินทาง', 'ค่าตอบแทน', 'อื่น ๆ'], required: true },
    { key: 'Unit', label: 'หน่วยงานเจ้าของเรื่อง', type: 'text', required: true },
    { key: 'DueDate', label: 'ต้องดำเนินการภายใน', type: 'date', required: true },
    { key: 'Note', label: 'สิ่งที่ต้องแก้ไขหรือติดตาม', type: 'textarea', required: false }
  ]
};
```

ห้ามเก็บชื่อผู้รับเงิน เลขบัญชี หรือจำนวนเงินรายบุคคล

</details>

<details>
<summary>งานเทคโนโลยีสารสนเทศ: แจ้งปัญหาคอมพิวเตอร์</summary>

```javascript
const CONFIG = {
  title: 'แจ้งปัญหาคอมพิวเตอร์',
  sheetName: 'Records',
  idPrefix: 'IT',
  showList: true,
  statuses: ['รอดำเนินการ', 'กำลังแก้ไข', 'รออะไหล่', 'เสร็จแล้ว'],
  fields: [
    { key: 'Location', label: 'ห้องหรือสถานที่', type: 'text', required: true },
    { key: 'AssetNo', label: 'เลขครุภัณฑ์ (ถ้ามี)', type: 'text', required: false },
    { key: 'Problem', label: 'อาการ', type: 'textarea', required: true },
    { key: 'Urgency', label: 'ความเร่งด่วน', type: 'select', options: ['ปกติ', 'ด่วน'], required: true }
  ]
};
```

เปลี่ยนชื่อและตัวเลือกเล็กน้อยก็ใช้เป็นระบบแจ้งซ่อมอาคารได้

</details>

<details>
<summary>งานประชาสัมพันธ์: ขอเผยแพร่ข่าว</summary>

```javascript
const CONFIG = {
  title: 'ขอเผยแพร่ข่าวประชาสัมพันธ์',
  sheetName: 'Records',
  idPrefix: 'PR',
  showList: true,
  statuses: ['รับเรื่อง', 'กำลังจัดทำ', 'รอตรวจ', 'เผยแพร่แล้ว'],
  fields: [
    { key: 'Unit', label: 'หน่วยงานที่ขอ', type: 'text', required: true },
    { key: 'Topic', label: 'หัวข้อข่าว', type: 'text', required: true },
    { key: 'PublishDate', label: 'วันที่ต้องการเผยแพร่', type: 'date', required: true },
    { key: 'Channel', label: 'ช่องทาง', type: 'select', options: ['เว็บไซต์', 'Facebook', 'จอประชาสัมพันธ์', 'ทุกช่องทาง'], required: true },
    { key: 'Detail', label: 'รายละเอียด', type: 'textarea', required: true }
  ]
};
```

</details>

<details>
<summary>งานบริการการศึกษา: ขอยืมอุปกรณ์การสอน</summary>

```javascript
const CONFIG = {
  title: 'ขอยืมอุปกรณ์การสอน',
  sheetName: 'Records',
  idPrefix: 'EQ',
  showList: true,
  statuses: ['รออนุมัติ', 'ยืมอยู่', 'คืนแล้ว', 'ไม่อนุมัติ'],
  fields: [
    { key: 'Item', label: 'อุปกรณ์', type: 'select', options: ['ไมโครโฟน', 'โปรเจกเตอร์', 'ปลั๊กพ่วง', 'โน้ตบุ๊ก'], required: true },
    { key: 'Quantity', label: 'จำนวน', type: 'number', required: true },
    { key: 'Unit', label: 'หน่วยงานที่ยืม', type: 'text', required: true },
    { key: 'BorrowDate', label: 'วันที่ยืม', type: 'date', required: true },
    { key: 'ReturnDate', label: 'วันที่คืน', type: 'date', required: true }
  ]
};
```

ระบบยังไม่ตรวจว่าอุปกรณ์ถูกยืมไปแล้วหรือไม่ เจ้าหน้าที่ต้องดูก่อนอนุมัติ

</details>

## โค้ดทั้งหมด

### Code.gs

```javascript
// ===== แก้เฉพาะส่วนนี้ให้เป็นงานของคุณ =====
const CONFIG = {
  title: 'ทะเบียนหนังสือรับ',
  sheetName: 'Records',
  idPrefix: 'IN',
  showList: true, // false = ผู้ใช้ส่งเรื่องได้ แต่ไม่เห็นรายการของคนอื่น
  statuses: ['รับเรื่อง', 'เสนอแล้ว', 'ส่งต่อแล้ว', 'เสร็จสิ้น'],
  fields: [
    { key: 'DocNo', label: 'เลขที่หนังสือ', type: 'text', required: true },
    { key: 'DocDate', label: 'ลงวันที่', type: 'date', required: true },
    { key: 'FromUnit', label: 'จากหน่วยงาน', type: 'text', required: true },
    { key: 'Subject', label: 'เรื่อง', type: 'textarea', required: true },
    { key: 'Urgency', label: 'ความเร่งด่วน', type: 'select', options: ['ปกติ', 'ด่วน', 'ด่วนที่สุด'], required: true }
  ]
};
// ===== จบส่วนที่ต้องแก้ =====

const TIME_ZONE = 'Asia/Bangkok';

// เปิดหน้าเว็บ
function doGet() {
  return HtmlService.createHtmlOutputFromFile('Index')
    .setTitle(CONFIG.title)
    .addMetaTag('viewport', 'width=device-width, initial-scale=1');
}

// กด Run ครั้งเดียวก่อนใช้งาน เพื่ออนุญาตสิทธิ์และสร้างชีต
function setup() {
  getSheet_();
}

// หน้าเว็บเรียก: ขอชื่อระบบ ช่องกรอก และรายการล่าสุด
function getPageData() {
  return {
    title: CONFIG.title,
    showList: CONFIG.showList,
    fields: CONFIG.fields,
    records: listRecords('')
  };
}

// หน้าเว็บเรียก: บันทึกรายการใหม่
function createRecord(form) {
  const values = CONFIG.fields.map(function (field) {
    return checkValue_(field, form && form[field.key]);
  });
  const lock = LockService.getScriptLock();
  lock.waitLock(10000); // รอคิวไม่เกิน 10 วินาที กันเลขที่ซ้ำ
  try {
    const sheet = getSheet_();
    const id = nextId_(sheet);
    const row = sheet.getLastRow() + 1;
    if (row > sheet.getMaxRows()) sheet.insertRowsAfter(sheet.getMaxRows(), 100);
    const range = sheet.getRange(row, 1, 1, values.length + 3);
    range.setNumberFormats([formats_()]); // เก็บข้อความเป็นข้อความ เช่น 1/2569 ไม่ให้กลายเป็นวันที่
    range.setValues([[id, new Date()].concat(values, CONFIG.statuses[0])]);
    sheet.getRange(row, values.length + 3).setDataValidation(
      SpreadsheetApp.newDataValidation().requireValueInList(CONFIG.statuses, true).build()
    );
    SpreadsheetApp.flush();
    return id;
  } finally {
    lock.releaseLock();
  }
}

// หน้าเว็บเรียก: 10 รายการล่าสุด หรือค้นหาจากทุกรายการ
function listRecords(keyword) {
  if (!CONFIG.showList) return [];
  const sheet = SpreadsheetApp.getActiveSpreadsheet().getSheetByName(CONFIG.sheetName);
  if (!sheet || sheet.getLastRow() < 2) return [];
  checkHeaders_(sheet);
  const word = String(keyword || '').trim().toLowerCase();
  return sheet.getRange(2, 1, sheet.getLastRow() - 1, headers_().length).getValues()
    .filter(function (row) { return row[0] !== ''; })
    .map(function (row) {
      return {
        id: showValue_(row[0]),
        createdAt: showValue_(row[1], 'dd/MM/yyyy HH:mm'),
        values: CONFIG.fields.map(function (field, i) {
          return { label: field.label, value: showValue_(row[i + 2]) };
        }),
        status: showValue_(row[row.length - 1])
      };
    })
    .filter(function (record) {
      const text = [record.id, record.createdAt, record.status]
        .concat(record.values.map(function (item) { return item.value; })).join(' ');
      return !word || text.toLowerCase().includes(word);
    })
    .reverse()
    .slice(0, 10);
}

// ฟังก์ชันที่ลงท้ายด้วย _ หน้าเว็บเรียกไม่ได้
function headers_() {
  return ['ID', 'CreatedAt'].concat(CONFIG.fields.map(function (f) { return f.key; }), 'Status');
}

function formats_() {
  const byType = { date: 'dd/MM/yyyy', number: '0.##' };
  return ['@', 'dd/MM/yyyy HH:mm'].concat(CONFIG.fields.map(function (f) { return byType[f.type] || '@'; }), '@');
}

function getSheet_() {
  const book = SpreadsheetApp.getActiveSpreadsheet();
  let sheet = book.getSheetByName(CONFIG.sheetName);
  if (!sheet) {
    sheet = book.insertSheet(CONFIG.sheetName);
    sheet.appendRow(headers_());
    sheet.setFrozenRows(1);
  }
  checkHeaders_(sheet);
  return sheet;
}

function checkHeaders_(sheet) {
  const expected = headers_();
  const actual = sheet.getRange(1, 1, 1, expected.length).getValues()[0].map(String);
  if (actual.join('|') !== expected.join('|')) {
    throw new Error('หัวคอลัมน์ในชีต ' + CONFIG.sheetName + ' ไม่ตรงกับ CONFIG ให้เปลี่ยนชื่อแท็บเดิมเก็บไว้ แล้วรัน setup ใหม่');
  }
}

function nextId_(sheet) {
  const lastRow = sheet.getLastRow();
  if (lastRow < 2) return CONFIG.idPrefix + '0001';
  const numbers = sheet.getRange(2, 1, lastRow - 1, 1).getValues().map(function (row) {
    return Number(String(row[0]).slice(CONFIG.idPrefix.length)) || 0;
  });
  return CONFIG.idPrefix + String(Math.max.apply(null, numbers) + 1).padStart(4, '0');
}

function checkValue_(field, input) {
  const text = String(input === undefined || input === null ? '' : input).trim().slice(0, 500);
  if (!text) {
    if (field.required) throw new Error('กรุณากรอก ' + field.label);
    return '';
  }
  if (field.type === 'select' && !field.options.includes(text)) throw new Error(field.label + ' ไม่อยู่ในตัวเลือก');
  if (field.type === 'number') {
    const number = Number(text);
    if (!(number > 0)) throw new Error(field.label + ' ต้องเป็นตัวเลขมากกว่า 0');
    return number;
  }
  if (field.type === 'date') {
    if (!/^\d{4}-\d{2}-\d{2}$/.test(text)) throw new Error(field.label + ' ไม่ถูกต้อง');
    return Utilities.parseDate(text + ' 12:00', TIME_ZONE, 'yyyy-MM-dd HH:mm');
  }
  return /^[=+\-@]/.test(text) ? "'" + text : text; // กันข้อความกลายเป็นสูตร
}

function showValue_(value, pattern) {
  if (Object.prototype.toString.call(value) === '[object Date]') {
    return Utilities.formatDate(value, TIME_ZONE, pattern || 'dd/MM/yyyy');
  }
  return String(value).replace(/^'(?=[=+\-@])/, '');
}
```

### Index.html

```html
<!DOCTYPE html>
<html lang="th">
<head>
  <base target="_top">
  <meta charset="utf-8">
  <style>
    * { box-sizing: border-box; }
    body { font-family: Sarabun, Tahoma, sans-serif; max-width: 680px; margin: 0 auto; padding: 20px; color: #17302a; background: #f3f7f5; line-height: 1.5; }
    form, li { background: #fff; border: 1px solid #cfdcd6; border-radius: 8px; padding: 16px; }
    label { display: block; margin-bottom: 12px; font-weight: 600; }
    input, select, textarea, button { width: 100%; font: inherit; padding: 10px; margin-top: 4px; border: 1px solid #8fb8a8; border-radius: 6px; background: #fff; }
    button { background: #1b6b55; color: #fff; border: 0; font-weight: 600; cursor: pointer; }
    button:disabled { background: #6b7a76; }
    ul { list-style: none; padding: 0; }
    li { margin-bottom: 8px; overflow-wrap: anywhere; }
    .status { float: right; background: #eaf3ee; border-radius: 6px; padding: 0 8px; }
    #message { min-height: 1.5em; font-weight: 600; }
  </style>
</head>
<body>
  <h1 id="title">กำลังโหลด...</h1>
  <form id="form">
    <div id="fields"></div>
    <button id="submit" type="submit" disabled>บันทึก</button>
  </form>
  <p id="message" role="status"></p>
  <section id="records" hidden>
    <h2>รายการล่าสุด</h2>
    <label>ค้นหา <input id="search" type="search" placeholder="พิมพ์คำแล้วกด Enter"></label>
    <ul id="list"></ul>
  </section>

  <script>
    const el = function (id) { return document.getElementById(id); };
    let fields = [];

    function showError(error) {
      el('message').textContent = 'เกิดข้อผิดพลาด: ' + error.message;
      el('submit').disabled = false;
    }

    function addField(field) {
      const label = document.createElement('label');
      label.textContent = field.label + (field.required ? ' *' : '');
      const tag = field.type === 'select' ? 'select' : field.type === 'textarea' ? 'textarea' : 'input';
      const input = document.createElement(tag);
      if (tag === 'input') input.type = field.type;
      if (field.type === 'number') { input.min = 0; input.step = 'any'; }
      if (tag === 'select') {
        [''].concat(field.options).forEach(function (text) {
          const option = document.createElement('option');
          option.value = text;
          option.textContent = text || 'เลือก';
          input.appendChild(option);
        });
      }
      input.id = 'field-' + field.key;
      input.required = Boolean(field.required);
      label.appendChild(input);
      el('fields').appendChild(label);
    }

    function renderList(records) {
      el('list').replaceChildren();
      if (!records.length) {
        const empty = document.createElement('li');
        empty.textContent = 'ไม่พบรายการ';
        el('list').appendChild(empty);
      }
      records.forEach(function (record) {
        const li = document.createElement('li');
        const status = document.createElement('span');
        status.className = 'status';
        status.textContent = record.status;
        const head = document.createElement('strong');
        head.textContent = record.id + ' · ' + record.createdAt;
        li.append(status, head);
        record.values.forEach(function (item) {
          if (!item.value) return;
          const line = document.createElement('div');
          line.textContent = item.label + ': ' + item.value;
          li.appendChild(line);
        });
        el('list').appendChild(li);
      });
    }

    function loadList() {
      google.script.run.withSuccessHandler(renderList).withFailureHandler(showError).listRecords(el('search').value);
    }

    el('form').addEventListener('submit', function (event) {
      event.preventDefault();
      const data = {};
      fields.forEach(function (field) { data[field.key] = el('field-' + field.key).value; });
      el('submit').disabled = true;
      el('message').textContent = 'กำลังบันทึก...';
      google.script.run
        .withSuccessHandler(function (id) {
          el('message').textContent = 'บันทึกแล้ว เลขที่ ' + id;
          el('form').reset();
          el('search').value = '';
          el('submit').disabled = false;
          if (!el('records').hidden) loadList();
        })
        .withFailureHandler(showError)
        .createRecord(data);
    });

    el('search').addEventListener('change', loadList);

    google.script.run
      .withSuccessHandler(function (page) {
        fields = page.fields;
        el('title').textContent = page.title;
        fields.forEach(addField);
        el('records').hidden = !page.showList;
        if (page.showList) renderList(page.records);
        el('submit').disabled = false;
      })
      .withFailureHandler(function (error) {
        el('title').textContent = 'เปิดระบบไม่สำเร็จ';
        el('message').textContent = error.message;
      })
      .getPageData();
  </script>
</body>
</html>
```

## ถ้าติดปัญหา

| อาการ | วิธีแก้ |
| --- | --- |
| ไม่พบไฟล์ HTML | ตั้งชื่อไฟล์ว่า `Index` ตัว I ใหญ่ ไม่ต้องพิมพ์ `.html` |
| หัวคอลัมน์ไม่ตรงกับ CONFIG | เปลี่ยนชื่อแท็บเดิมเก็บไว้ แล้วรัน `setup` ใหม่ |
| หน้าเว็บขึ้นว่าเปิดระบบไม่สำเร็จ | อ่านข้อความใต้ปุ่ม แล้วตรวจว่าวาง `CONFIG` ครบถึง `};` |
| แก้โค้ดแล้วผู้ใช้ยังเห็นของเดิม | **Deploy > Manage deployments** กดรูปดินสอ เลือก **New version** |
