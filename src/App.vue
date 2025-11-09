<template>
  <div class="p-6 space-y-4">
    <div class="flex space-x-4">
      <button
        @click="previewPDF"
        class="bg-blue-600 text-white px-4 py-2 rounded hover:bg-blue-700"
      >
        แสดงตัวอย่าง PDF
      </button>

      <button
        @click="downloadPDF"
        class="bg-green-600 text-white px-4 py-2 rounded hover:bg-green-700"
      >
        ดาวน์โหลด PDF
      </button>
    </div>

    <!-- ✅ แสดง PDF แบบฝังหน้าเว็บ -->
    <div v-if="pdfUrl" class="mt-4 border rounded overflow-hidden">
      <iframe :src="pdfUrl" width="100%" height="600px" />
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import pdfMake from '@/plugins/pdfmake'

const pdfUrl = ref('')

// ========== ฟังก์ชันสร้างเอกสาร (Doc Definition) ==========
const createDocDefinition = () => ({
  pageSize: 'A4',
  pageOrientation: 'portrait',
  pageMargins: [20, 20, 20, 20],
  content: [
    {
    columns: [
    { text: '', width: '*' }, // ช่องซ้ายว่างๆ เพื่อดันให้กลางอยู่กึ่งกลางจริง
    { 
      text: 'มหาวิทยาลัยพะเยา', 
      fontSize: 6, 
      alignment: 'center', 
      width: 'auto' 
    },
    { 
      text: 'เลขที่นำส่ง ...24/...2569', 
      fontSize: 6, 
      alignment: 'right',
      width: '*' 
    }
  ],
  margin: [0, 0, 0, 8]
},

{ 
  text: 'ใบนำส่งการเงิน (กรณีนำส่งเงินลูกหนี้)', 
  fontSize: 6, 
  alignment: 'center',
  margin: [0, 0, 0, 20]
},

  {
  columns: [
    { 
      text: [
    'ข้าพเจ้า นายฉัตรชัย สันธู เบอร์โทรติดต่อ',
    { text: '054-466-666 ต่อ 7103', decoration: 'underline' },
    ' สังกัด ',{ text: "โรงพยาบาลมหาลัยพะเยา", decoration: 'underline' },
  ], 
      fontSize: 6, 
      alignment: 'left', 
      width: '*' ,
      noWrap: true
    },
    { 
      text: "วันที่ 30 ตุลาคม", 
      fontSize: 6, 
      alignment: 'right',
      width: '*' 
    }
  ],
  margin: [8, 0, 0, 6]
},
  {
  fontSize: 6,
  alignment: 'left',
  margin: [0, 0, 0, 10],
  noWrap: true,
  text: [
    'ส่งเงืนรายได้ ',
    { text: 'ค่าบริการทางการแพทย์ ของโรงพยาบาลมหาวิทยาลัยพะเยา', decoration: 'underline' },
    ' กองทุนเพื่อการศึกษา'
  ]
},
{
  text:"รหัสโครงการ -",
  alignment: 'left',
  margin: [0, 0, 0, 3],
  fontSize: 6,
},
  
  {
      

      table: {
  headerRows: 3,
  widths: [30, 90, '*', 70, 80], // === 5 คอลัมน์
  body: [
    // Header
    [
      { text: 'ลำดับที่', style: 'th', alignment: 'center', fontSize: 6 ,rowSpan:2},
      { text: 'เลขที่เอกสารอ้างอิง', style: 'th', alignment: 'center', fontSize: 6 ,rowSpan:2},
      { text: 'รายการ', style: 'th', alignment: 'center', fontSize: 6 ,rowSpan:2},
      { text: 'จำนวน/บาท', style: 'th', alignment: 'center', fontSize: 6,rowSpan:2 },
      { text: 'หมายเหตุ', style: 'th', alignment: 'center', fontSize: 6 ,rowSpan:2}
    ],
    
    ["","","","",""],
    ["1","7006/06","ค่าบริการทางการแพทย์(รพ.พะเยา)","55,566.00","ล้างลูกหนี้-ประกันสังคม"],
    ["2","7007/06","ค่าบริการทางการแพทย์(รพ.ประกันสังคม)","81,061.97","รายได้-ค่าบริการทางการแพทย์"],
    ["3","7008/06","ค่าบริการทางการแพทย์(รพ.ประกันสังคม)","607,186.67","ล้างลูกหนี้(ประกันสังคม)-เหมาจ่าย"],
    ["4","","","",""],
    ["5","","","",""],
     ["6","","","",""],
     ["7","","","",""],
     ["8","","","",""],   
      ["","","เจ็ดแสนสี่หมื่นสามพันแปดร้อยสิบสี่บาทหกสิบหกสตางค","743,814.64",""],  
  ],
      
  
},

      layout: {
        fillColor: (rowIndex) => (rowIndex < 3 ? '#f2f2f2' : null),
        hLineWidth: () => 0.5,
        vLineWidth: () => 0.5,
      },
    },
    
{
  columns: [
    { 
      text: [
    'นำเงินฝากเข้าบัญชีกรุงไทย เลขที่บัญชี 671-2-90667-9',
    { text: 'ชื่อบัญชี โรงพยาบาลมหาวิทยาลัยกพะเยา  จำนวนเงิน', decoration: 'underline' },
    ' สังกัด ',{ text: "โรงพยาบาลมหาลัยพะเยา", decoration: 'underline' },
  ], 
      fontSize: 6, 
      alignment: 'left', 
      width: '*' ,
      noWrap: true
    },
    { 
      text: "", 
      fontSize: 6, 
      alignment: 'right',
      width: '*' 
    }
  ],
  margin: [8, 0, 0, 6]
},

  ],
  styles: {
    th: { bold: true, fontSize: 9, color: 'black' },
  },
  defaultStyle: {
    font: 'THSarabunNew',
    fontSize: 9,
  },
})

// ========== แสดงตัวอย่าง PDF ==========
const previewPDF = () => {
  const docDefinition = createDocDefinition()
  pdfMake.createPdf(docDefinition).getDataUrl((dataUrl) => {
    pdfUrl.value = dataUrl
  })
}

// ========== ดาวน์โหลด PDF ==========
const downloadPDF = () => {
  const docDefinition = createDocDefinition()
  pdfMake.createPdf(docDefinition).download('report.pdf')
}
</script>
