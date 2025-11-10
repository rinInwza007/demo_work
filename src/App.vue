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
    { text: '', width: '*' },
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
    widths: [30, 90, '*', 70, 80],
    body: [
      // Header
      [
        { text: 'ลำดับที่', alignment: 'center', fontSize: 6, rowSpan: 2 },
        { text: 'เลขที่เอกสารอ้างอิง', alignment: 'center', fontSize: 6, rowSpan: 2 },
        { text: 'รายการ', alignment: 'center', fontSize: 6, rowSpan: 2 },
        { text: 'จำนวน/บาท', alignment: 'center', fontSize: 6, rowSpan: 2 },
        { text: 'หมายเหตุ', alignment: 'center', fontSize: 6, rowSpan: 2 }
      ],

      ["", "", "", "", ""],

      [
        { text: "1", alignment: 'center', fontSize: 6 },
        { text: "7006/06", alignment: 'center', fontSize: 6 },
        { text: "ค่าบริการทางการแพทย์(รพ.พะเยา)", alignment: 'left', fontSize: 6 },
        { text: "55,566.00", alignment: 'right', fontSize: 6 },
        { text: "ล้างลูกหนี้-ประกันสังคม", alignment: 'center', fontSize: 6 }
      ],

      [
        { text: "2", alignment: 'center', fontSize: 6 },
        { text: "7007/06", alignment: 'center', fontSize: 6 },
        { text: "ค่าบริการทางการแพทย์(รพ.ประกันสังคม)", alignment: 'left', fontSize: 6 },
        { text: "81,061.97", alignment: 'right', fontSize: 6 },
        { text: "รายได้-ค่าบริการทางการแพทย์", alignment: 'center', fontSize: 6 }
      ],
      [
        { text: "3", alignment: 'center', fontSize: 6 },
        { text: "7008/06", alignment: 'center', fontSize: 6 },
        { text: "ค่าบริการทางการแพทย์(รพ.ประกันสังคม)", alignment: 'left', fontSize: 6 },
        { text: "607,186.67", alignment: 'right', fontSize: 6 },
        { text: "ล้างลูกหนี้(ประกันสังคม)-เหมาจ่าย", alignment: 'center', fontSize: 6 }
      ],
      [
        { text: "4", alignment: 'center', fontSize: 6 },
        { text: ""},
        { text: "" },
        { text: ""},
        { text: ""}
      ],
      [
        { text: "5", alignment: 'center', fontSize: 6 },
        { text: ""},
        { text: "" },
        { text: ""},
        { text: ""}
      ],
      [
        { text: "6", alignment: 'center', fontSize: 6 },
        { text: ""},
        { text: "" },
        { text: ""},
        { text: ""}
      ],
      [
        { text: "7", alignment: 'center', fontSize: 6 },
        { text: ""},
        { text: "" },
        { text: ""},
        { text: ""}
      ],
      [
        { text: "8", alignment: 'center', fontSize: 6 },
        { text: ""},
        { text: "" },
        { text: ""},
        { text: ""}
      ],

    ]
  },
  layout: {

        hLineWidth: () => 0.5,
        vLineWidth: () => 0.5,
      },
},

{
  table: {
    widths: [379, 70,80],
    body: [
      [
        { text: 'เจ็ดแสนสี่หมื่นสามพันแปดร้อยสิบสี่บาทหกสิบหกสตางค์', alignment: 'center', fontSize: 6, },
        { text: '743,814.64', alignment: 'right', fontSize: 6,  },
        { text: '', alignment: 'right', fontSize: 6,  }
      ]
    ]
  },
  layout: {

        hLineWidth: () => 0.5,
        vLineWidth: () => 0.5,
  }
      },



    //columns1
 {
  columns: [
    {
      stack: [
        {
          canvas: [
            {
              type: 'rect',
              x: -5,
              y: 0,
              w: 10,
              h: 8,
              lineWidth: 1,
              lineColor: 'black'
            }
          ],
          relativePosition: { x: -12, y: 2 }
        },
        {
          text: '     นำเงินฝากเข้าบัญชีกรุงไทย        เลขที่บัญชี     671-2-90667-9',
          fontSize: 6
        },
        {
          text: "     ชื่อบัญชี  โรงพยาบาลมหาวิทยาลัยพะเยา      จำนวนเงิน",
          fontSize: 6
        }
      ],
      alignment: 'left',
      width: '*',
      noWrap: true
    },
    {
      text: [
        { text: '                                           -   ', decoration: 'underline' },
        ' ',
        { text: "บาท" }
      ],
      fontSize: 6,
      alignment: 'right',
      width: '*',
      noWrap: true
    },
  ],
  margin: [50, 10, 100, 6]
},
//columns 2
{
  columns: [
    {
      stack: [
        {
          canvas: [
            {
              type: 'rect',
              x: -5,
              y: 0,
              w: 10,
              h: 8,
              lineWidth: 1,
              lineColor: 'black'
            },
            {
    type: 'polyline',
    lineWidth: 1,
    closePath: false,
    points: [
      { x: -2.5, y: 4 },
      { x: -0.5, y: 5.5 },
      { x: 2.5, y: 2.5 }
    ],
    color: 'black'
  }
          ],
          relativePosition: { x: -12, y: 2 }
        },
        {
          text: '     นำเงินฝากเข้าบัญชีกรุงไทย        เลขที่บัญชี     980-9-61729-1',
          fontSize: 6
        },
        {
          text: "     ชื่อบัญชี  มหาวิทยาลัยพะเยา(กองทุนทั่วไป)      จำนวนเงิน",
          fontSize: 6
        }
      ],
      alignment: 'left',
      width: '*',
      noWrap: true
    },
    {
      text: [
        { text: '                          743,814.64   ', decoration: 'underline' },
        ' ',
        { text: "บาท" }
      ],
      fontSize: 6,
      alignment: 'right',
      width: '*',
      noWrap: true
    },
  ],
  margin: [50, 10, 100, 6]
},
//columns3
{
  columns: [
    {
      stack: [
        {
          canvas: [
            {
              type: 'rect',
              x: -5,
              y: 0,
              w: 10,
              h: 8,
              lineWidth: 1,
              lineColor: 'black'
            }
          ],
          relativePosition: { x: -12, y: 2 }
        },
        {
          text: '     นำเงินฝากเข้าบัญชีกรุงไทย        เลขที่บัญชี     662-0-96023-5',
          fontSize: 6
        },
        {
          text: "     ชื่อบัญชี  กองทุนเพื่อการจัดตั้งธนาคารเลือด      จำนวนเงิน",
          fontSize: 6
        }
      ],
      alignment: 'left',
      width: '*',
      noWrap: true
    },
    {
      text: [
        { text: '                                           -   ', decoration: 'underline' },
        ' ',
        { text: "บาท" }
      ],
      fontSize: 6,
      alignment: 'right',
      width: '*',
      noWrap: true
    },
  ],
  margin: [50, 10, 100, 6]
},
//ลายเซ็น

  {
  columns: [
    {
      stack: [
        {
          text: 'ลงชื่อ',
          fontSize: 6,
          margin:[40,30,0,10],
          alignment:"left"
        },
        {
          text: "(นายฉัตรชัย สันธู)",
          fontSize: 6,
        margin:[0,0,0,2],
          alignment:"center"
        },
        {
          text: "ผู้นำส่งเงิน",
          fontSize: 6,
          margin:[0,0,0,2],
          alignment:"center"
        },
        {
          text: "วันที่ 30 ตุลาคม 2568",
          fontSize: 6,
         margin:[0,0,0,2],
          alignment:"center"
        }
      ],
      alignment: 'left',
      width: '*',
      noWrap: true
    },
    {
      stack: [
        {
          text: 'ลงชื่อ',
          fontSize: 6,
          margin:[40,30,0,10],
          alignment:"left"
        },
        {
          text: "(.........................................................................)",
          fontSize: 6,
        margin:[0,0,0,2],
          alignment:"center"
        },
        {
          text: "วันที่ 30 ตุลาคม 2568",
          fontSize: 6,
          margin:[0,0,0,2],
          alignment:"center"
        },

      ],
      alignment: 'left',
      width: '*',
      noWrap: true
    },
  ],
  margin: [50, 10, 100, 6]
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
