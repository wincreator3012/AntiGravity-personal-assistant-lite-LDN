# 🚀 HƯỚNG DẪN CÀI ĐẶT TỰ ĐỘNG HỆ THỐNG "PA LITE" VỚI AI

Để thiết lập toàn bộ hệ thống PA Lite (Cơ sở dữ liệu, Giao diện Web, và Bộ lệnh dòng chảy) lên máy tính của bạn, bạn KHÔNG cần tự tạo từng file một. Hãy nhờ Trí tuệ Nhân tạo (như AntiGravity, Cursor, hoặc Claude/ChatGPT có quyền truy cập ổ cứng) tự động code và tạo ra hệ thống cho bạn.

### CÁC BƯỚC THỰC HIỆN:
1. Tạo một thư mục (Folder) trống trên máy tính để làm nơi lưu trữ hệ thống (Ví dụ: `D:\PA_Lite_System`).
2. Mở ứng dụng Trợ lý AI của bạn (Ví dụ: AntiGravity hoặc Cursor) và trỏ không gian làm việc (Workspace) vào thư mục đó.
3. **Copy toàn bộ khối lệnh (Mega-Prompt) trong khung xám bên dưới.**
4. Dán (Paste) vào khung chat với AI và nhấn Enter. Chờ AI tự động code và viết ra mọi file cần thiết.

---

### BẮT ĐẦU COPY TỪ DƯỚI ĐÂY 👇

````text
Bạn là chuyên gia thiết lập hệ thống quản lý công việc (Productivity System Builder). Hãy tạo cho tôi toàn bộ bộ khung của Hệ thống "PA Lite" ngay trong thư mục gốc hiện tại. Tuyệt đối không giải thích dài dòng, hãy dùng công cụ (tools) tạo và ghi file để tự động viết ra các file dưới đây một cách chính xác tuyệt đối:

### PHẦN 1: TẠO 5 FILE CƠ SỞ DỮ LIỆU (Định dạng .md)

Tạo file `Task Systems.md`:
```markdown
# 📅 Bảng Việc Hôm Nay

## 🎯 3 Việc Quan Trọng Nhất (Top 3 Priorities)

## 🔄 Thói Quen Hàng Ngày (Routines)

## 📝 Các Việc Cần Làm Khác (Tasks)

---
## 🔭 Tầm nhìn xa (Ngày mai & Tuần tới)
```

Tạo file `Notebook.md`:
```markdown
# 📝 Trạm Nháp & Ghi Chú (Notebook)

## 💡 Ý tưởng đột xuất (Ideas)

## ✅ Tác vụ phát sinh (Tasks)
### 🚨 Gấp trong hôm nay
### 🌅 Gấp trong ngày mai
### 🛋️ Không gấp (Thuộc dự án)

---
## 🗄️ Đã xử lý (Old)
```

Tạo file `Projects.md`:
```markdown
# 🗃️ Kho Dự Án (Projects)

## 📌 [Tên Dự Án Đầu Tiên Của Bạn]
- [ ] Việc cần hoàn thành

## 📌 Đầu việc chờ triển khai (Backlog)
```

Tạo file `Routine.md`:
```markdown
# 🔄 Kho Thói Quen (Routine)

Thêm các thói quen định kỳ của bạn bằng dạng thẻ tag ở cuối dòng:
- [ ] Tập thể dục 15 phút sớm [Daily]
- [ ] Đọc 10 trang sách [Daily]
- [ ] Lập kế hoạch tuần [Weekly-Mon]
- [ ] Báo cáo tổng kết chặng [Monthly-15]
```

Tạo file `Records.md`:
```markdown
# 🏆 Hồ Sơ Lưu Trữ (Records)

> Dữ liệu thành tựu hàng ngày của bạn sẽ được AI tự động gom vào đây sau lệnh /pa-summarize.
```

---
### PHẦN 2: TẠO THƯ MỤC VÀ 4 FILE LỆNH AI (Workflows)

Tạo một thư mục con tên là `.agents`, bên trong có thư mục con tên là `workflows` (Đường dẫn: `.agents/workflows/`). Sau đó tạo 4 file md trong thư mục đó:

Tạo file `.agents/workflows/pa-start.md`:
```markdown
---
description: Khởi động ngày làm việc mới (Setup Task Systems)
---
Quy trình thực hiện lệnh pa-start (Khởi tạo ngày mới):

1. **Ghi nhận Hành trang ngày mai:** Đọc bề mặt `Task Systems.md`. Thu thập toàn bộ công việc chưa hoàn thành `[ ]`.
2. **Kích hoạt Thói quen (Routines):** Đọc `Routine.md`. Dựa vào Thứ/Ngày hiện tại, bốc các dòng task có thẻ phân loại tương ứng (ví dụ: `[Daily]`). 
3. **Cấu trúc lại Bảng Việc:** Xóa và Ghi đè (Overwrite) toàn bộ `Task Systems.md` bằng cấu trúc mới trọn vẹn dành cho ngày hôm nay (Top 3, Routines, Tasks...). Chèn các việc và thói quen vừa lấy vào đúng mục.
4. **Báo cáo:** Nhắn một câu tĩnh tại báo hiệu ngày mới bắt đầu, và hỏi user chọn Top 3 ưu tiên.
```

Tạo file `.agents/workflows/pa-sync.md`:
```markdown
---
description: Đồng bộ dòng chảy (Gom nháp từ Notebook vào Hệ thống)
---
Quy trình thực hiện lệnh pa-sync (Đồng bộ giữa ngày):

1. **Quét Trạm Nháp:** Đọc toàn bộ nội dung trong file `Notebook.md`.
2. **Dịch chuyển (Routing):**
   - Từ `💡 Ý tưởng đột xuất`: Bốc sang file `Projects.md` dưới dạng Backlog.
   - Từ `🚨 Gấp trong hôm nay` & `🌅 Gấp trong ngày mai`: Bốc thẳng sang `Task Systems.md`.
   - Từ `🛋️ Không gấp`: Bốc vào `Projects.md`.
3. **Dọn dẹp:** Đảm bảo `Notebook.md` rỗng sạch sẽ, chỉ giữ nguyên lại các tiêu đề Heading góc (Skeleton) và phần `🗄️ Đã xử lý (Old)`. Báo cáo hoàn tất.
```

Tạo file `.agents/workflows/pa-summarize.md`:
```markdown
---
description: Đóng gói ngày (Summarize), ghi nhận kỷ lục và xóa rỗng vạch xuất phát
---
Quy trình thực hiện lệnh pa-summarize (Thở ra & Đóng gói):

1. **Gom Thành Tựu:** Đọc `Task Systems.md`, thu gom tất cả task hoàn thành `[x]`. 
2. **Ghi Sổ Lưu Trữ:** Mở `Records.md`. Nối (Append) toàn bộ việc `[x]` vào dưới cùng, kèm tiêu đề `## 🏆 Ngày [DD/MM/YYYY]`.
3. **Thực hành Tĩnh tại:** KHÔNG xóa rỗng hoàn toàn `Task Systems.md`. Hãy GHI ĐÈ bằng khung xương (skeleton) gốc với các tiêu đề mục rỗng để ngày mai dùng. Báo cáo chúc ngủ ngon.
```

Tạo file `.agents/workflows/pa-search.md`:
```markdown
---
description: Khảo sát thông tin toàn hệ thống 5 files và trả lời
---
Quy trình thực hiện pa-search:
Khi được gọi, quét đọc lỏng qua cả 5 files hệ thống. Ráp nối mảng dữ liệu để trả lời đúng yêu cầu tìm kiếm của người dùng. Trả về tin nhắn tự nhiên, dõng dạc.
```

---
### PHẦN 3: TẠO GIAO DIỆN WEB CỤC BỘ (index.html)

Tạo file `index.html` cung cấp Giao diện tương tác có ghim biểu đồ Echart. Hãy copy chính xác cụm HTML sau:

```html
<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>PA Lite - Trạm Điều Khiển</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/echarts/dist/echarts.min.js"></script>
    <style>body{font-family:sans-serif; background:#f7f9fc; color:#1a202c;} .task-list-item input[type="checkbox"]{accent-color:#4CAF50; width:1.2rem; height:1.2rem; cursor:pointer;} .task-list-item.checked{text-decoration:line-through;color:#a0aec0;}</style>
</head>
<body class="p-8">
    <div class="max-w-5xl mx-auto flex justify-between items-center mb-8">
        <div>
            <h1 class="text-2xl font-bold">PA Lite Dashboard</h1>
            <p class="text-gray-500">Hệ sinh thái công việc siêu tập trung</p>
        </div>
        <div class="flex items-center gap-4">
            <span id="todayProgress" class="font-medium text-emerald-600 bg-emerald-50 px-3 py-1 rounded-full border border-emerald-200 hidden">Hoàn thành: 0/0</span>
            <button id="authBtn" class="bg-blue-600 text-white px-4 py-2 rounded shadow">📁 KẾT NỐI THƯ MỤC</button>
        </div>
    </div>
    
    <div id="dashboard" class="max-w-5xl mx-auto" style="display: none;">
        <!-- Chart -->
        <div class="mb-6 bg-white rounded p-5 border border-gray-200" id="chart-section" style="display: none;">
            <h2 class="font-medium text-gray-800 mb-2">📈 Nhịp Điệu Tựu Thành (7 Ngày)</h2>
            <div id="activityChart" style="width: 100%; height: 200px;"></div>
        </div>
        
        <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
            <!-- Left -->
            <div class="space-y-4">
                <h2 class="text-lg font-bold">📅 Bảng Việc Hôm Nay</h2>
                <div class="bg-white p-4 rounded border"><h3 class="font-bold text-red-600">🎯 Top 3 Ưu Tiên</h3><div id="top3-list" class="space-y-2 mt-2"></div></div>
                <div class="bg-white p-4 rounded border"><h3 class="font-bold text-blue-600">🔄 Thói Quen</h3><div id="routine-list" class="space-y-2 mt-2"></div></div>
                <div class="bg-white p-4 rounded border">
                    <h3 class="font-bold text-gray-700">📝 Việc Khác</h3><div id="tasks-list" class="space-y-2 mt-2 mb-3"></div>
                    <div class="flex gap-2"><input type="text" id="newTaskInput" class="flex-1 bg-gray-50 border rounded px-2" placeholder="Thêm việc..."><button onclick="addEntry('Task Systems.md', '## 📝 Các Việc Cần Làm Khác (Tasks)', 'newTaskInput', true)" class="bg-gray-800 text-white px-3 rounded">+</button></div>
                </div>
            </div>
            
            <!-- Right -->
            <div class="space-y-4">
                <h2 class="text-lg font-bold">🧠 Trạm Nháp (Notebook)</h2>
                <div class="bg-yellow-50 p-4 rounded border border-yellow-200">
                    <h3 class="font-bold text-yellow-700">💡 Ý Tưởng</h3><div id="ideas-list" class="space-y-2 mt-2 mb-3"></div>
                    <div class="flex gap-2"><input type="text" id="newIdeaInput" class="flex-1 border rounded px-2" placeholder="Viết nháp..."><button onclick="addEntry('Notebook.md', '## 💡 Ý tưởng đột xuất (Ideas)', 'newIdeaInput', false)" class="bg-yellow-600 text-white px-3 rounded">Lưu</button></div>
                </div>
                <div class="bg-white p-4 rounded border">
                    <h3 class="font-bold text-gray-700 mb-2">✅ Phân Loại Tác Vụ</h3>
                    <h4 class="text-sm font-semibold text-red-500">🚨 Hôm nay</h4><div id="urgent-today-list" class="mb-2"></div><div class="flex mb-3"><input type="text" id="nt1" class="flex-1 border rounded text-xs px-1"><button onclick="addEntry('Notebook.md', '### 🚨 Gấp trong hôm nay', 'nt1', true)" class="bg-gray-200 px-2 rounded">+</button></div>
                    <h4 class="text-sm font-semibold text-orange-500">🌅 Ngày mai</h4><div id="urgent-tmr-list" class="mb-2"></div><div class="flex mb-3"><input type="text" id="nt2" class="flex-1 border rounded text-xs px-1"><button onclick="addEntry('Notebook.md', '### 🌅 Gấp trong ngày mai', 'nt2', true)" class="bg-gray-200 px-2 rounded">+</button></div>
                    <h4 class="text-sm font-semibold text-green-600">🛋️ Không gấp</h4><div id="backlog-list" class="mb-2"></div><div class="flex"><input type="text" id="nt3" class="flex-1 border rounded text-xs px-1"><button onclick="addEntry('Notebook.md', '### 🛋️ Không gấp (Thuộc dự án)', 'nt3', true)" class="bg-gray-200 px-2 rounded">+</button></div>
                </div>
            </div>
        </div>
    </div>
    
    <script>
        let directoryHandle = null;
        let tCount = 0, cCount = 0;

        document.getElementById('authBtn').addEventListener('click', async () => {
            directoryHandle = await window.showDirectoryPicker({ mode: 'readwrite' });
            document.getElementById('authBtn').textContent = '✅ Đã Kết Nối';
            document.getElementById('authBtn').classList.replace('bg-blue-600', 'bg-green-600');
            document.getElementById('dashboard').style.display = 'block';
            document.getElementById('todayProgress').style.display = 'inline-block';
            await loadDashboard();
        });

        async function getFile(n) { try { return await (await (await directoryHandle.getFileHandle(n)).getFile()).text(); } catch(e) { return null; } }
        async function saveFile(n, c) { const w = await (await directoryHandle.getFileHandle(n)).createWritable(); await w.write(c); await w.close(); await loadDashboard(); }

        function ex(content, tag, isCb=true) {
            if(!content) return [];
            let lines = content.split('\n'), cap = false, items = [];
            for(let l of lines) {
                if(l.startsWith(tag)) { cap = true; continue; }
                if(cap && l.startsWith('#')) break;
                if(cap) {
                    let m = isCb ? l.match(/^- \[([xX\s])\]\s*(.*)/) : l.match(/^-\s*(.*)/);
                    if(m && l.length>2) {
                        if(isCb) { tCount++; if(m[1].toLowerCase()==='x') cCount++; }
                        items.push({raw: l, checked: isCb ? m[1].toLowerCase()==='x' : false, text: isCb ? m[2] : m[1]});
                    }
                }
            } return items;
        }

        async function tog(n, raw, ch) {
            let c = await getFile(n); if(!c) return;
            await saveFile(n, c.replace(raw, raw.replace(/^- \[([xX\s])\]/, `- [${ch ? 'x' : ' '}]`)));
        }

        async function addEntry(n, tag, id, isCb) {
            let v = document.getElementById(id).value.trim(); if(!v) return;
            let c = await getFile(n); if(!c) return;
            let lines = c.split('\n'), out = [], done = false;
            for(let l of lines) { out.push(l); if(!done && l.startsWith(tag)) { out.push((isCb ? '- [ ] ' : '- ') + v); done = true; } }
            document.getElementById(id).value = ''; await saveFile(n, out.join('\n'));
        }

        function ren(id, items, fn, isCb=true) {
            let el = document.getElementById(id); el.innerHTML = '';
            if(!items.length) { el.innerHTML = '<span class="text-gray-400 text-sm">Trống</span>'; return; }
            items.forEach(i => {
                let d = document.createElement('div'); d.className = `flex gap-2 text-sm ${i.checked ? 'line-through text-gray-400' : ''}`;
                if(isCb) { let c = document.createElement('input'); c.type='checkbox'; c.checked=i.checked; c.onchange=(e)=>tog(fn,i.raw,e.target.checked); d.appendChild(c); }
                else { let sm = document.createElement('span'); sm.textContent='•'; sm.className='text-yellow-500'; d.appendChild(sm); }
                let t = document.createElement('span'); t.textContent=i.text; d.appendChild(t); el.appendChild(d);
            });
        }
        
        function renderChart(c) {
            if(!c) return; let lines=c.split('\n'), dates=[], counts=[], cDate=null, cCount=0;
            lines.forEach(l => {
                let m = l.match(/^## .*Ngày (.*)/i);
                if(m) { if(cDate) { dates.push(cDate); counts.push(cCount); } cDate=m[1]; cCount=0; }
                else if(cDate && l.match(/^- \[x\]/gi)) cCount++;
            });
            if(cDate) { dates.push(cDate); counts.push(cCount); }
            dates = dates.slice(-7); counts = counts.slice(-7);
            if(dates.length) {
                document.getElementById('chart-section').style.display='block';
                echarts.init(document.getElementById('activityChart')).setOption({
                    tooltip:{trigger:'axis'}, grid:{top:20,right:20,bottom:20,left:30},
                    xAxis:{type:'category',data:dates}, yAxis:{type:'value',minInterval:1},
                    series:[{data:counts,type:'bar',itemStyle:{color:'#3B82F6',borderRadius:[4,4,0,0]},barWidth:'40%'}]
                });
            }
        }

        async function loadDashboard() {
            tCount = 0; cCount = 0;
            let ts = await getFile('Task Systems.md'), nb = await getFile('Notebook.md'), rc = await getFile('Records.md');
            if(ts) { ren('top3-list', ex(ts, '## 🎯 3 Việc Quan Trọng Nhất'), 'Task Systems.md'); ren('routine-list', ex(ts, '## 🔄 Thói Quen Hàng Ngày'), 'Task Systems.md'); ren('tasks-list', ex(ts, '## 📝 Các Việc Cần Làm Khác'), 'Task Systems.md'); }
            if(nb) { ren('ideas-list', ex(nb, '## 💡 Ý tưởng đột xuất', false), 'Notebook.md', false); ren('urgent-today-list', ex(nb, '### 🚨 Gấp trong hôm nay'), 'Notebook.md'); ren('urgent-tmr-list', ex(nb, '### 🌅 Gấp trong ngày mai'), 'Notebook.md'); ren('backlog-list', ex(nb, '### 🛋️ Không gấp'), 'Notebook.md'); }
            if(rc) renderChart(rc);
            
            let p = document.getElementById('todayProgress'); p.textContent = `Tiến độ: ${cCount}/${tCount}`;
            if(tCount>0 && cCount===tCount) p.textContent = `🎉 Hoàn tất!`;
        }
    </script>
</body>
</html>
```

Hãy phản hồi lại cho tôi ngay khi bạn (AI) thực thi xong khối lệnh này. Hệ thống đã được lắp ráp thành công!
````
👆 KẾT THÚC COPY TẠI ĐÂY
