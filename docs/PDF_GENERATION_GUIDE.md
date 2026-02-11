# Generating PDFs from Markdown Files

This environment (WSL2) has no `pip`, no `pandoc`, no `sudo` access, and Chrome/Puppeteer fails due to missing shared libraries. The working solution is **PDFKit via Node.js**.

## Quick Setup

```bash
# Install pdfkit in /tmp (no project pollution)
cd /tmp && npm install pdfkit

# Then run a Node.js script to generate the PDF
node /tmp/generate-pdf.js
```

## Reusable Script Template

Save the script below to `/tmp/generate-pdf.js`, adjusting `INPUT_FILE` and `OUTPUT_FILE`:

```js
const fs = require('fs');
const PDFDocument = require('/tmp/node_modules/pdfkit');

const INPUT_FILE = '/path/to/input.md';
const OUTPUT_FILE = '/path/to/output.pdf';

const mdContent = fs.readFileSync(INPUT_FILE, 'utf-8');

const doc = new PDFDocument({
  size: 'A4',
  margins: { top: 50, bottom: 50, left: 50, right: 50 },
  bufferPages: true,
  info: {
    Title: 'Document Title',
    Author: '{{NOM_APP}} Project',
  }
});

const stream = fs.createWriteStream(OUTPUT_FILE);
doc.pipe(stream);

const PAGE_WIDTH = doc.page.width - 100;

const COLORS = {
  title: '#1a1a2e',
  h2: '#16213e',
  h3: '#0f3460',
  text: '#333333',
  muted: '#666666',
  accent: '#2c3e50',
  tableBorder: '#cccccc',
  tableHeader: '#e8eaf6',
  tableAlt: '#f5f5f5',
  codeBg: '#f0f0f0',
  hrColor: '#cccccc',
  blockquoteBorder: '#3498db',
  blockquoteText: '#555555',
};

function ensureSpace(needed) {
  if (doc.y + needed > doc.page.height - 60) {
    doc.addPage();
  }
}

function drawHR() {
  ensureSpace(20);
  doc.moveDown(0.5);
  doc.moveTo(50, doc.y)
     .lineTo(50 + PAGE_WIDTH, doc.y)
     .strokeColor(COLORS.hrColor)
     .lineWidth(1)
     .stroke();
  doc.moveDown(0.5);
}

function writeRichText(text, options = {}) {
  const fontSize = options.fontSize || 10;
  const color = options.color || COLORS.text;
  const indent = options.indent || 0;

  const segments = [];
  let remaining = text;
  const regex = /\*\*(.+?)\*\*/g;
  let match;
  let lastIndex = 0;

  while ((match = regex.exec(text)) !== null) {
    if (match.index > lastIndex) {
      segments.push({ text: text.slice(lastIndex, match.index), bold: false });
    }
    segments.push({ text: match[1], bold: true });
    lastIndex = regex.lastIndex;
  }
  if (lastIndex < text.length) {
    segments.push({ text: text.slice(lastIndex), bold: false });
  }
  if (segments.length === 0) {
    segments.push({ text, bold: false });
  }

  // Handle inline code within segments
  const finalSegments = [];
  for (const seg of segments) {
    const codeParts = seg.text.split(/`([^`]+)`/g);
    for (let i = 0; i < codeParts.length; i++) {
      if (!codeParts[i]) continue;
      finalSegments.push({
        text: codeParts[i],
        bold: seg.bold,
        code: i % 2 === 1
      });
    }
  }

  const x = 50 + indent;
  const width = PAGE_WIDTH - indent;

  if (finalSegments.length === 1) {
    const seg = finalSegments[0];
    const font = seg.code ? 'Courier' : (seg.bold ? 'Helvetica-Bold' : 'Helvetica');
    const size = seg.code ? fontSize - 1 : fontSize;
    doc.font(font).fontSize(size).fillColor(color)
       .text(seg.text, x, doc.y, { width, lineGap: 2 });
  } else {
    let first = true;
    for (const seg of finalSegments) {
      const font = seg.code ? 'Courier' : (seg.bold ? 'Helvetica-Bold' : 'Helvetica');
      const size = seg.code ? fontSize - 1 : fontSize;
      doc.font(font).fontSize(size).fillColor(color);
      if (first) {
        doc.text(seg.text, x, doc.y, { width, continued: finalSegments.indexOf(seg) < finalSegments.length - 1, lineGap: 2 });
        first = false;
      } else {
        doc.text(seg.text, { continued: finalSegments.indexOf(seg) < finalSegments.length - 1, lineGap: 2 });
      }
    }
  }
}

function drawTable(headers, rows) {
  const colCount = headers.length;
  const colWidths = [];

  if (colCount === 3) {
    colWidths.push(PAGE_WIDTH * 0.28, PAGE_WIDTH * 0.12, PAGE_WIDTH * 0.60);
  } else if (colCount === 4) {
    colWidths.push(PAGE_WIDTH * 0.25, PAGE_WIDTH * 0.15, PAGE_WIDTH * 0.35, PAGE_WIDTH * 0.25);
  } else {
    const w = PAGE_WIDTH / colCount;
    for (let i = 0; i < colCount; i++) colWidths.push(w);
  }

  const cellPadding = 4;
  const fontSize = 8.5;

  function drawRow(cells, isHeader, isAlt) {
    const cellHeights = cells.map((cell, i) => {
      doc.font(isHeader ? 'Helvetica-Bold' : 'Helvetica').fontSize(fontSize);
      const cleanCell = cell.replace(/\*\*/g, '');
      return doc.heightOfString(cleanCell, { width: colWidths[i] - cellPadding * 2 }) + cellPadding * 2;
    });
    const rowHeight = Math.max(...cellHeights, 18);

    ensureSpace(rowHeight + 5);

    let x = 50;
    const y = doc.y;

    if (isHeader) {
      doc.rect(x, y, PAGE_WIDTH, rowHeight).fill(COLORS.tableHeader);
    } else if (isAlt) {
      doc.rect(x, y, PAGE_WIDTH, rowHeight).fill(COLORS.tableAlt);
    }

    for (let i = 0; i < cells.length; i++) {
      doc.rect(x, y, colWidths[i], rowHeight)
         .strokeColor(COLORS.tableBorder).lineWidth(0.5).stroke();

      const cleanCell = cells[i].replace(/\*\*/g, '');
      const font = (isHeader || cells[i].includes('**')) ? 'Helvetica-Bold' : 'Helvetica';
      doc.font(font).fontSize(fontSize).fillColor(COLORS.text)
         .text(cleanCell, x + cellPadding, y + cellPadding, {
           width: colWidths[i] - cellPadding * 2,
           lineGap: 1
         });

      x += colWidths[i];
    }

    doc.y = y + rowHeight;
  }

  drawRow(headers, true, false);
  rows.forEach((row, idx) => drawRow(row, false, idx % 2 === 1));
  doc.moveDown(0.3);
}

// --- Parse and render markdown ---

const lines = mdContent.split('\n');
let i = 0;

while (i < lines.length) {
  const line = lines[i];

  // H1
  if (line.startsWith('# ')) {
    ensureSpace(40);
    doc.font('Helvetica-Bold').fontSize(22).fillColor(COLORS.title)
       .text(line.slice(2), 50, doc.y, { width: PAGE_WIDTH });
    doc.moveDown(0.3);
    doc.moveTo(50, doc.y).lineTo(50 + PAGE_WIDTH, doc.y)
       .strokeColor(COLORS.title).lineWidth(2).stroke();
    doc.moveDown(0.8);
    i++; continue;
  }

  // H2
  if (line.startsWith('## ')) {
    ensureSpace(35);
    doc.moveDown(0.3);
    doc.font('Helvetica-Bold').fontSize(15).fillColor(COLORS.h2)
       .text(line.slice(3), 50, doc.y, { width: PAGE_WIDTH });
    doc.moveDown(0.1);
    doc.moveTo(50, doc.y).lineTo(50 + PAGE_WIDTH, doc.y)
       .strokeColor('#ddd').lineWidth(0.5).stroke();
    doc.moveDown(0.4);
    i++; continue;
  }

  // H3
  if (line.startsWith('### ')) {
    ensureSpace(25);
    doc.moveDown(0.2);
    doc.font('Helvetica-Bold').fontSize(12).fillColor(COLORS.h3)
       .text(line.slice(4), 50, doc.y, { width: PAGE_WIDTH });
    doc.moveDown(0.3);
    i++; continue;
  }

  // HR
  if (line.trim() === '---') {
    drawHR();
    i++; continue;
  }

  // Blockquote
  if (line.startsWith('> ')) {
    ensureSpace(20);
    const quoteText = line.slice(2);
    const x = 55;
    const startY = doc.y;
    doc.font('Helvetica-Oblique').fontSize(10).fillColor(COLORS.blockquoteText)
       .text(quoteText, x + 8, doc.y, { width: PAGE_WIDTH - 15, lineGap: 2 });
    const endY = doc.y;
    doc.moveTo(x, startY - 2).lineTo(x, endY + 2)
       .strokeColor(COLORS.blockquoteBorder).lineWidth(2.5).stroke();
    doc.moveDown(0.3);
    i++; continue;
  }

  // Code block
  if (line.trim().startsWith('```')) {
    const codeLines = [];
    i++;
    while (i < lines.length && !lines[i].trim().startsWith('```')) {
      codeLines.push(lines[i]);
      i++;
    }
    i++; // skip closing ```

    const codeText = codeLines.join('\n');
    const codeHeight = doc.font('Courier').fontSize(8.5)
      .heightOfString(codeText, { width: PAGE_WIDTH - 20 }) + 16;
    ensureSpace(codeHeight + 10);

    const startY = doc.y;
    doc.roundedRect(50, startY, PAGE_WIDTH, codeHeight + 4, 3)
       .fill(COLORS.codeBg);
    doc.font('Courier').fontSize(8.5).fillColor('#333')
       .text(codeText, 58, startY + 8, { width: PAGE_WIDTH - 20, lineGap: 2 });
    doc.y = startY + codeHeight + 8;
    doc.moveDown(0.3);
    continue;
  }

  // Table
  if (line.trim().startsWith('|') && line.includes('|')) {
    const tableLines = [];
    while (i < lines.length && lines[i].trim().startsWith('|')) {
      tableLines.push(lines[i]);
      i++;
    }
    const headers = tableLines[0].trim().replace(/^\||\|$/g, '').split('|').map(s => s.trim());
    const rows = [];
    for (let t = 2; t < tableLines.length; t++) {
      const cells = tableLines[t].trim().replace(/^\||\|$/g, '').split('|').map(s => s.trim());
      rows.push(cells);
    }
    drawTable(headers, rows);
    continue;
  }

  // List item
  if (line.trim().startsWith('- ')) {
    ensureSpace(15);
    const content = line.trim().slice(2);
    const indent = line.indexOf('-');
    const bulletIndent = Math.min(indent, 4) * 5;

    doc.font('Helvetica').fontSize(10).fillColor(COLORS.accent)
       .text('•', 50 + bulletIndent, doc.y, { continued: false });
    doc.moveUp();
    writeRichText(content, { indent: bulletIndent + 12, fontSize: 10 });
    i++; continue;
  }

  // Empty line
  if (line.trim() === '') {
    doc.moveDown(0.2);
    i++; continue;
  }

  // Regular paragraph
  ensureSpace(15);
  writeRichText(line, { fontSize: 10 });
  i++;
}

// Add page numbers
const pageCount = doc.bufferedPageRange().count;
for (let p = 0; p < pageCount; p++) {
  doc.switchToPage(p);
  doc.font('Helvetica').fontSize(8).fillColor('#999')
     .text(`Page ${p + 1} / ${pageCount}`, 50, doc.page.height - 35, {
       width: PAGE_WIDTH,
       align: 'center'
     });
}

doc.end();

stream.on('finish', () => {
  console.log('PDF generated: ' + OUTPUT_FILE);
});
```

## Supported Markdown Features

- H1, H2, H3 headers (with underlines)
- **Bold** text (`**bold**`)
- `Inline code` (backticks)
- Code blocks (triple backticks)
- Tables (pipe-delimited, with header styling and alternating row colors)
- Blockquotes (`>`)
- Bullet lists (`-`)
- Horizontal rules (`---`)
- Automatic page breaks and page numbering

## Limitations

- No image support (PDFKit can handle images but the script doesn't parse `![]()`  markdown syntax)
- No nested lists
- No numbered lists
- No links (rendered as plain text)
- Column widths are preset for 3 or 4 columns; other counts get equal widths

## Why This Approach

| Approach | Status in WSL2 |
|----------|---------------|
| `pandoc` + LaTeX | Not installed, needs `sudo` |
| `pip install weasyprint` | No `pip` available |
| `md-to-pdf` (npx) | Fails: Chrome missing `libnspr4.so` and other shared libs |
| **`pdfkit` (Node.js)** | **Works — pure JS, no system deps** |
