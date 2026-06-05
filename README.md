# 🚀 How to Download Protected View-Only Files from Google Drive

Have you ever been stuck with a view-only file on Google Drive that you desperately needed to download? You're in the right place! 

Follow this simple, interactive guide to grab your files in just a few clicks. No third-party sketchy software required! ✨

---

## 🛠️ Step-by-Step Guide

### Step 1: Open the File 📂
Open or Preview the view-only or protected file you want to download directly in your browser from Google Drive.

### Step 2: Fire up the Developer Console 💻
We need to access the browser's developer console. Click to reveal the shortcut for your browser:

<details>
<summary>🌐 <b>Google Chrome or Mozilla Firefox</b></summary>
<br>
Press: <code>Shift + Ctrl + J</code> (Windows/Linux) or <code>Option + ⌘ + J</code> (Mac)
</details>

<details>
<summary>🌊 <b>Microsoft Edge</b></summary>
<br>
Press: <code>Shift + Ctrl + I</code>
</details>

<details>
<summary>🧭 <b>Apple Safari</b></summary>
<br>
Press: <code>Option + ⌘ + C</code>
</details>

*You should now see a panel open up on the side or bottom of your screen!*

### Step 3: Navigate to the Console Tab 🎛️
Inside the Developer Tools window, click on the **"Console"** tab. It's usually right next to "Elements" or "Inspector".

### Step 4: Run the Magic Script 🪄
Copy the exact JavaScript code below and paste it directly into the console. Hit **Enter** to run it.

```javascript
let jspdf = document.createElement( "script" );
jspdf.onload = function () {
let pdf = new jsPDF();
let elements = document.getElementsByTagName( "img" );
for ( let i in elements) {
let img = elements[i];
if (!/^blob:/.test(img.src)) {
continue ;
}
let canvasElement = document.createElement( 'canvas' );
let con = canvasElement.getContext( "2d" );
canvasElement.width = img.width;
canvasElement.height = img.height;
con.drawImage(img, 0, 0,img.width, img.height);
let imgData = canvasElement.toDataURL( "image/jpeg" , 1.0);
pdf.addImage(imgData, 'JPEG' , 0, 0);
pdf.addPage();
}
pdf.save( "download.pdf" );
};
jspdf.src = 'https://cdnjs.cloudflare.com/ajax/libs/jspdf/1.3.2/jspdf.min.js' ;
document.body.appendChild(jspdf);
```

### Step 5: Wait for the Download ⏳
Sit back and relax! Your browser will now begin compiling the document and automatically trigger a download for `download.pdf`. 

> **Pro Tip:** This might take a few minutes depending on how large the file is and the number of pages. Grab a coffee! ☕

---
🎉 **Success!** You now have your PDF locally!
