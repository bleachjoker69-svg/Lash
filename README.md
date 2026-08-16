<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mary Kay 美容顧客紀錄系統</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@400;500;700&display=swap" rel="stylesheet">
    <style>
        body { font-family: 'Noto Sans TC', sans-serif; background-color: #f7f6f6; color: #4a4a4a; }
        ::-webkit-scrollbar { display: none; }
    </style>
</head>
<body class="bg-[#f7f6f6] min-h-screen pb-12 text-base">
    <div id="app" class="max-w-lg mx-auto relative pb-12"></div>

    <script>
        let clients = JSON.parse(localStorage.getItem('mk_clients') || JSON.stringify([
            {
                id: 'c1',
                name: '澪兒',
                phone: '0910279959',
                birthday: '1994-04-13',
                ig: 'skaura413',
                lineId: 'Lin.0413',
                careStatus: { '0day': true, '2day': true, '2week': false, '2month': false },
                records: [
                    {
                        date: '2026-08-14',
                        serviceType: '基礎保養體驗',
                        skinTypeChoice: '混合性肌膚 (T字部位易出油，兩頰偏乾)',
                        concerns: ['缺水 / 乾燥', '毛孔粗大'],
                        routine: ['洗面乳', '化妝水', '乳液 / 面霜', '安瓶 / 高機能精華油', 'A酸 / A醇 (煥膚保養)', '水光針 / 玻尿酸導入', '皮秒雷射 (淡斑/縮毛孔)'],
                        overallScore: 85,
                        scores: { skinType: 2, sensitive: 1, eyeArea: 2, hydration: 3, spot: 2, pore: 4, acne: 1, wrinkle: 2, blackhead: 3 },
                        purchaseItem: '幻時保濕組',
                        purchaseAmount: 3200,
                        photos: []
                    }
                ]
            }
        ]));

        let currentView = 'form';
        let selectedCareFilter = null;
        let searchQuery = '';
        let analyticsSearch = '';
        let expandedClientId = null;
        let previewImage = null;

        let formData = {
            date: new Date().toISOString().split('T')[0],
            serviceType: '基礎保養體驗',
            name: '',
            phone: '',
            lineId: '',
            ig: '',
            birthday: '',
            nextVisit: '',
            skinTypeChoice: '混合性肌膚 (T字部位易出油，兩頰偏乾)',
            concerns: ['缺水 / 乾燥', '毛孔粗大'],
            routine: ['洗面乳', '化妝水', '乳液 / 面霜'],
            purchaseItem: '',
            purchaseAmount: '',
            overallScore: '',
            skinScores: { skinType: '', sensitive: '', eyeArea: '', hydration: '', spot: '', pore: '', acne: '', wrinkle: '', blackhead: '' },
            photos: []
        };

        const SKIN_METRICS = [
            { key: 'skinType', label: '膚質' },
            { key: 'sensitive', label: '敏感' },
            { key: 'eyeArea', label: '眼部' },
            { key: 'hydration', label: '水潤度' },
            { key: 'spot', label: '色斑' },
            { key: 'pore', label: '毛孔' },
            { key: 'acne', label: '痘痘' },
            { key: 'wrinkle', label: '細紋' },
            { key: 'blackhead', label: '黑頭' }
        ];

        function showToast(msg) {
            let toast = document.createElement('div');
            toast.className = 'fixed top-4 left-1/2 transform -translate-x-1/2 z-50 px-6 py-3.5 rounded-full shadow-lg bg-[#d4a3a3] text-white font-bold text-base transition-all';
            toast.innerText = msg;
            document.body.appendChild(toast);
            setTimeout(() => toast.remove(), 2500);
        }

        function calculateAge(birthday) {
            if (!birthday) return null;
            const birthDate = new Date(birthday);
            const today = new Date();
            let age = today.getFullYear() - birthDate.getFullYear();
            const m = today.getMonth() - birthDate.getMonth();
            if (m < 0 || (m === 0 && today.getDate() < birthDate.getDate())) age--;
            return age >= 0 ? age : null;
        }

        function saveClients() {
            localStorage.setItem('mk_clients', JSON.stringify(clients));
        }

        function toggleArrayItem(field, val) {
            let idx = formData[field].indexOf(val);
            if (idx > -1) {
                formData[field].splice(idx, 1);
            } else {
                formData[field].push(val);
            }
            render();
        }

        function handlePhotoUpload(input) {
            let files = Array.from(input.files);
            files.forEach(file => {
                let reader = new FileReader();
                reader.onload = (e) => {
                    formData.photos.push(e.target.result);
                    render();
                };
                reader.readAsDataURL(file);
            });
        }

        function renderRadarSVG(first, latest) {
            const center = 100, radius = 70;
            const getCoords = (i, val) => {
                const angle = (Math.PI * 2 / 9) * i - Math.PI / 2;
                const r = ((val ? Math.abs(Number(val)) : 1) / 6) * radius;
                return `${center + r * Math.cos(angle)},${center + r * Math.sin(angle)}`;
            };
            const fPoints = SKIN_METRICS.map((m, i) => getCoords(i, first ? first[m.key] : 1)).join(' ');
            const lPoints = SKIN_METRICS.map((m, i) => getCoords(i, latest ? latest[m.key] : 1)).join(' ');

            return `
                <svg viewBox="0 0 200 200" class="w-full h-52 mx-auto">
                    ${[1, 2, 3, 4, 5, 6].map(lvl => `<polygon points="${SKIN_METRICS.map((_, i) => getCoords(i, lvl)).join(' ')}" fill="none" stroke="#e5e7eb" stroke-width="1" />`).join('')}
                    ${SKIN_METRICS.map((m, i) => {
                        const angle = (Math.PI * 2 / 9) * i - Math.PI / 2;
                        const lx = center + (radius + 22) * Math.cos(angle);
                        const ly = center + (radius + 22) * Math.sin(angle);
                        const end = getCoords(i, 6);
                        return `<line x1="${center}" y1="${center}" x2="${end.split(',')[0]}" y2="${end.split(',')[1]}" stroke="#e5e7eb" stroke-width="1" /><text x="${lx}" y="${ly}" text-anchor="middle" dominant-baseline="middle" class="text-[11px] fill-stone-600 font-semibold">${m.label}</text>`;
                    }).join('')}
                    <polygon points="${fPoints}" fill="rgba(156, 163, 175, 0.3)" stroke="#9ca3af" stroke-width="1.5" />
                    <polygon points="${lPoints}" fill="rgba(212, 163, 163, 0.35)" stroke="#d4a3a3" stroke-width="2" />
                </svg>
            `;
        }

        function render() {
            const app = document.getElementById('app');
            app.innerHTML = `
                ${previewImage ? `<div class="fixed inset-0 z-50 bg-black/80 backdrop-blur-sm flex items-center justify-center p-4" onclick="previewImage=null; render();"><div class="relative max-w-3xl w-full"><button class="absolute -top-10 right-0 text-white text-2xl p-2 font-bold">✕ 關閉</button><img src="${previewImage}" class="w-full max-h-[85vh] object-contain rounded-2xl" /></div></div>` : ''}
                <div class="pt-8 pb-4 px-6 text-center sticky top-0 bg-[#f7f6f6]/95 backdrop-blur z-10">
                    <h1 class="text-xl font-bold text-stone-800 tracking-wide">Mary Kay 美容顧客紀錄系統</h1>
                </div>
                <div class="px-5">
                    <div class="grid grid-cols-3 gap-2.5 mb-6">
                        <button onclick="currentView='form'; render();" class="py-3.5 px-2 rounded-2xl font-bold text-sm sm:text-base flex items-center justify-center transition-colors text-center ${currentView === 'form' ? 'bg-rose-50 text-rose-900 border border-rose-200 shadow-sm' : 'bg-[#ebebeb] text-stone-600'}">+ 新增紀錄</button>
                        <button onclick="currentView='history'; render();" class="py-3.5 px-2 rounded-2xl font-bold text-sm sm:text-base flex items-center justify-center transition-colors text-center ${currentView === 'history' ? 'bg-rose-50 text-rose-900 border border-rose-200 shadow-sm' : 'bg-[#ebebeb] text-stone-600'}">顧客資料庫 (${clients.length})</button>
                        <button onclick="currentView='analytics'; render();" class="py-3.5 px-2 rounded-2xl font-bold text-sm sm:text-base flex items-center justify-center transition-colors text-center ${currentView === 'analytics' ? 'bg-rose-50 text-rose-900 border border-rose-200 shadow-sm' : 'bg-[#ebebeb] text-stone-600'}">測膚分析</button>
                    </div>

                    ${currentView === 'form' ? renderForm() : currentView === 'history' ? renderHistory() : renderAnalytics()}
                </div>
            `;
        }

        function renderForm() {
            return `
                <form onsubmit="handleFormSubmit(event)" class="space-y-6">
                    <div class="bg-gradient-to-r from-rose-50 to-pink-50 border border-rose-100 rounded-3xl p-5 flex items-center justify-between">
                        <div>
                            <h3 class="text-sm font-bold text-stone-900">公司線上肌膚檢測網頁</h3>
                            <p class="text-xs text-stone-600">點擊直接開啟線上測膚系統</p>
                        </div>
                        <a href="https://s.mkbit.io/a8QR1k" target="_blank" class="px-4 py-2.5 bg-[#d4a3a3] text-white text-sm font-bold rounded-xl shadow-xs hover:bg-[#c29292]">前往測膚 ↗</a>
                    </div>

                    <div class="bg-white rounded-3xl p-6 shadow-sm space-y-5">
                        <h2 class="text-lg font-bold text-stone-800">顧客基本資料</h2>
                        <div class="space-y-4">
                            <div class="grid grid-cols-2 gap-4">
                                <div>
                                    <label class="block text-sm font-bold text-stone-500 mb-1.5">日期</label>
                                    <input type="date" value="${formData.date}" onchange="formData.date=this.value" class="w-full bg-[#f9f9f9] rounded-2xl px-4 py-3.5 text-base outline-none" />
                                </div>
                                <div>
                                    <label class="block text-sm font-bold text-stone-500 mb-1.5">服務項目</label>
                                    <select onchange="formData.serviceType=this.value" class="w-full bg-[#f9f9f9] rounded-2xl px-4 py-3.5 text-base outline-none">
                                        ${['膚質諮詢', '基礎保養體驗', '彩妝教學', '產品回購 / 面交', '其他'].map(i => `<option ${i === formData.serviceType ? 'selected' : ''}>${i}</option>`).join('')}
                                    </select>
                                </div>
                            </div>
                            <div class="grid grid-cols-2 gap-4">
                                <div>
                                    <label class="block text-sm font-bold text-stone-500 mb-1.5">客戶姓名 *必填</label>
                                    <input type="text" value="${formData.name}" oninput="formData.name=this.value; let f=clients.find(c=>c.name===this.value); if(f){formData.phone=f.phone||''; formData.lineId=f.lineId||''; formData.ig=f.ig||''; formData.birthday=f.birthday||''; render();}" placeholder="輸入姓名帶入舊客" class="w-full bg-[#f9f9f9] rounded-2xl px-4 py-3.5 text-base outline-none" />
                                </div>
                                <div>
                                    <label class="block text-sm font-bold text-stone-500 mb-1.5">電話號碼</label>
                                    <input type="tel" value="${formData.phone}" oninput="formData.phone=this.value" placeholder="輸入電話" class="w-full bg-[#f9f9f9] rounded-2xl px-4 py-3.5 text-base outline-none" />
                                </div>
                            </div>
                            <div class="grid grid-cols-2 gap-4">
                                <div>
                                    <label class="block text-sm font-bold text-stone-500 mb-1.5">LINE ID</label>
                                    <input type="text" value="${formData.lineId}" oninput="formData.lineId=this.value" placeholder="Line ID" class="w-full bg-[#f9f9f9] rounded-2xl px-4 py-3.5 text-base outline-none" />
                                </div>
                                <div>
                                    <label class="block text-sm font-bold text-stone-500 mb-1.5">IG 帳號</label>
                                    <input type="text" value="${formData.ig}" oninput="formData.ig=this.value" placeholder="@帳號" class="w-full bg-[#f9f9f9] rounded-2xl px-4 py-3.5 text-base outline-none" />
                                </div>
                            </div>
                            <div class="grid grid-cols-2 gap-4">
                                <div>
                                    <label class="block text-sm font-bold text-stone-500 mb-1.5">生日</label>
                                    <input type="date" value="${formData.birthday}" onchange="formData.birthday=this.value" class="w-full bg-[#f9f9f9] rounded-2xl px-4 py-3.5 text-base outline-none" />
                                </div>
                                <div>
                                    <label class="block text-sm font-bold text-stone-500 mb-1.5">下次預約</label>
                                    <input type="date" value="${formData.nextVisit}" onchange="formData.nextVisit=this.value" class="w-full bg-[#f9f9f9] rounded-2xl px-4 py-3.5 text-base outline-none" />
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- 美容諮詢問題 -->
                    <div class="bg-white rounded-3xl p-6 space-y-6 shadow-sm">
                        <h2 class="text-lg font-bold text-stone-800">✨ 美容諮詢問題</h2>
                        <div class="space-y-3">
                            <label class="block text-sm font-bold text-stone-700">1. 請問您目前認為自己的肌膚屬於哪種類型？</label>
                            <div class="space-y-2 text-sm">
                                ${[
                                    '乾性肌膚 (容易感到緊繃、偶爾脫皮)',
                                    '中性肌膚 (水油平衡，狀態相對穩定)',
                                    '油性肌膚 (容易出油、容易脫妝)',
                                    '混合性肌膚 (T字部位易出油，兩頰偏乾)',
                                    '敏感性肌膚 (容易泛紅、乾癢或刺痛)'
                                ].map(type => `
                                    <div onclick="formData.skinTypeChoice='${type}'; render();" class="flex items-center p-3.5 rounded-2xl cursor-pointer border transition ${formData.skinTypeChoice === type ? 'bg-rose-50 border-rose-200 text-rose-950 font-bold' : 'bg-[#f9f9f9] border-transparent'}">
                                        <div class="w-5 h-5 rounded-full border flex items-center justify-center mr-3.5 ${formData.skinTypeChoice === type ? 'border-[#d4a3a3] bg-[#d4a3a3]' : 'border-stone-400'}">
                                            ${formData.skinTypeChoice === type ? '<div class="w-2 h-2 bg-white rounded-full"></div>' : ''}
                                        </div>
                                        ${type}
                                    </div>
                                `).join('')}
                            </div>
                        </div>

                        <div class="space-y-3">
                            <label class="block text-sm font-bold text-stone-700">2. 您目前最想改善的肌膚狀況是什麼？ (可複選)</label>
                            <div class="grid grid-cols-2 gap-2.5 text-sm">
                                ${['缺水 / 乾燥', '痘痘 / 閉鎖性粉刺', '毛孔粗大', '細紋 / 缺乏彈性', '斑點 / 黑色素沉澱', '膚色暗沉 / 蠟黃', '容易泛紅 / 敏感'].map(item => {
                                    let chk = formData.concerns.includes(item);
                                    return `
                                        <div onclick="toggleArrayItem('concerns', '${item}')" class="flex items-center p-3.5 rounded-2xl cursor-pointer border transition ${chk ? 'bg-rose-50 border-rose-200 text-rose-950 font-bold' : 'bg-[#f9f9f9] border-transparent'}">
                                            <div class="w-5 h-5 rounded border flex items-center justify-center mr-3 ${chk ? 'border-[#d4a3a3] bg-[#d4a3a3] text-white' : 'border-stone-400'}">${chk ? '✓' : ''}</div>
                                            ${item}
                                        </div>
                                    `;
                                }).join('')}
                            </div>
                        </div>

                        <div class="space-y-3">
                            <label class="block text-sm font-bold text-stone-700">3. 檢視一下您目前的日常保養、安瓶或醫美步驟有哪些？ (可複選)</label>
                            <div class="grid grid-cols-2 gap-2.5 text-sm">
                                ${[
                                    '卸妝', '洗面乳', '化妝水', '精華液', '乳液 / 面霜', '眼霜', '白天防曬 / 隔離', '定期敷面膜 / 去角質', 
                                    '安瓶 / 高機能精華油', 'A酸 / A醇 (煥膚保養)', '水光針 / 玻尿酸導入', '皮秒雷射 (淡斑/縮毛孔)', '雷射光療 (淨膚/脈衝光)', '微整形 (肉毒/玻尿酸)', '目前幾乎沒有保養習慣'
                                ].map(item => {
                                    let chk = formData.routine.includes(item);
                                    return `
                                        <div onclick="toggleArrayItem('routine', '${item}')" class="flex items-center p-3.5 rounded-2xl cursor-pointer border transition ${chk ? 'bg-rose-50 border-rose-200 text-rose-950 font-bold' : 'bg-[#f9f9f9] border-transparent'}">
                                            <div class="w-5 h-5 rounded border flex items-center justify-center mr-3 ${chk ? 'border-[#d4a3a3] bg-[#d4a3a3] text-white' : 'border-stone-400'}">${chk ? '✓' : ''}</div>
                                            ${item}
                                        </div>
                                    `;
                                }).join('')}
                            </div>
                        </div>
                    </div>

                    <!-- 9大指標 -->
                    <div class="bg-white rounded-3xl p-6 shadow-sm border border-rose-100 space-y-4">
                        <h2 class="text-lg font-bold text-stone-800">公司肌膚檢測數據備份 (9大指標)</h2>
                        <div>
                            <label class="block text-sm font-bold text-stone-500 mb-1.5">綜合得分 (0-100分)</label>
                            <input type="number" value="${formData.overallScore}" oninput="formData.overallScore=this.value" placeholder="例如：78" class="w-full bg-[#f9f9f9] rounded-2xl px-4 py-3.5 text-lg font-bold outline-none" />
                        </div>
                        <div class="grid grid-cols-3 gap-3 text-sm">
                            ${SKIN_METRICS.map(m => `
                                <div class="bg-[#f9f9f9] p-2.5 rounded-2xl text-center">
                                    <span class="text-stone-600 block mb-1 font-medium">${m.label}</span>
                                    <input type="number" min="1" max="6" value="${formData.skinScores[m.key] || ''}" oninput="formData.skinScores['${m.key}']=this.value" placeholder="1~6分" class="w-full bg-white rounded-xl py-2 text-center text-base font-bold outline-none" />
                                </div>
                            `).join('')}
                        </div>
                    </div>

                    <!-- 產品與消費及照片 -->
                    <div class="bg-white rounded-3xl p-6 shadow-sm space-y-4">
                        <h2 class="text-lg font-bold text-stone-800">產品與消費</h2>
                        <div class="space-y-4">
                            <div>
                                <label class="block text-sm font-bold text-stone-500 mb-1.5">消費品名稱</label>
                                <input type="text" value="${formData.purchaseItem}" oninput="formData.purchaseItem=this.value" placeholder="例如：幻時保濕組" class="w-full bg-[#f9f9f9] rounded-2xl px-4 py-3.5 text-base outline-none" />
                            </div>
                            <div>
                                <label class="block text-sm font-bold text-stone-500 mb-1.5">單次消費金額 ($)</label>
                                <input type="number" value="${formData.purchaseAmount}" oninput="formData.purchaseAmount=this.value" placeholder="例如：3200" class="w-full bg-[#f9f9f9] rounded-2xl px-4 py-3.5 text-base outline-none" />
                            </div>
                            <div>
                                <label class="block text-sm font-bold text-stone-500 mb-1.5">膚況照片 / 截圖</label>
                                ${formData.photos.length > 0 ? `
                                    <div class="grid grid-cols-3 gap-2.5 mb-3">
                                        ${formData.photos.map((p, idx) => `
                                            <div class="relative">
                                                <img src="${p}" class="w-full h-28 object-cover rounded-xl" />
                                                <button type="button" onclick="formData.photos.splice(${idx},1); render();" class="absolute top-1.5 right-1.5 bg-black/60 text-white rounded-full w-6 h-6 flex items-center justify-center text-xs">✕</button>
                                            </div>
                                        `).join('')}
                                    </div>
                                ` : ''}
                                <label class="flex flex-col items-center justify-center w-full h-36 border-2 border-dashed border-stone-300 rounded-2xl bg-[#f9f9f9] cursor-pointer hover:bg-stone-100 transition">
                                    <span class="text-sm text-stone-500 font-bold">點擊上傳多張截圖 / 相片</span>
                                    <input type="file" accept="image/*" multiple onchange="handlePhotoUpload(this)" class="hidden" />
                                </label>
                            </div>
                        </div>
                    </div>

                    <button type="submit" class="w-full font-bold text-base py-4 rounded-2xl bg-[#d4a3a3] text-white hover:bg-[#c29292] shadow-lg">儲存顧客資料與測膚數值</button>
                </form>
            `;
        }

        function handleFormSubmit(e) {
            e.preventDefault();
            if (!formData.name) {
                showToast("請輸入客戶姓名 (必填)");
                return;
            }
            let existing = clients.find(c => c.name.toLowerCase() === formData.name.toLowerCase());
            let newRec = {
                date: formData.date,
                serviceType: formData.serviceType,
                overallScore: Number(formData.overallScore) || 0,
                scores: { ...formData.skinScores },
                skinTypeChoice: formData.skinTypeChoice,
                concerns: [...formData.concerns],
                routine: [...formData.routine],
                purchaseItem: formData.purchaseItem,
                purchaseAmount: Number(formData.purchaseAmount) || 0,
                photos: [...formData.photos]
            };

            if (existing) {
                existing.records.push(newRec);
                if (formData.phone) existing.phone = formData.phone;
                if (formData.birthday) existing.birthday = formData.birthday;
                if (formData.ig) existing.ig = formData.ig;
                if (formData.lineId) existing.lineId = formData.lineId;
            } else {
                clients.unshift({
                    id: 'c_' + Date.now(),
                    name: formData.name,
                    phone: formData.phone,
                    birthday: formData.birthday,
                    ig: formData.ig,
                    lineId: formData.lineId,
                    careStatus: { '0day': true, '2day': false, '2week': false, '2month': false },
                    records: [newRec]
                });
            }
            saveClients();
            showToast("資料已成功儲存！");
            currentView = 'history';
            render();
        }

        function renderHistory() {
            let filtered = clients.filter(c => c.name.toLowerCase().includes(searchQuery.toLowerCase()) || (c.phone && c.phone.includes(searchQuery)));
            if (selectedCareFilter) {
                filtered = filtered.filter(c => !(c.careStatus && c.careStatus[selectedCareFilter]));
            }

            return `
                <div class="space-y-4">
                    <div class="bg-white rounded-3xl p-5 shadow-sm space-y-4">
                        <input type="text" value="${searchQuery}" oninput="searchQuery=this.value; render();" placeholder="快速搜尋舊客姓名、電話..." class="w-full bg-[#f9f9f9] rounded-2xl px-4 py-3.5 text-base outline-none border border-stone-200" />
                        <div class="grid grid-cols-4 gap-2 text-xs">
                            ${['0day', '2day', '2week', '2month'].map((key, i) => `
                                <button type="button" onclick="selectedCareFilter = selectedCareFilter === '${key}' ? null : '${key}'; render();" class="py-2.5 rounded-xl text-center font-bold transition-all ${selectedCareFilter === key ? 'bg-[#d4a3a3] text-white shadow-md' : 'bg-stone-100 text-stone-700'}">
                                    ${['0天', '2天', '2週', '2個月'][i]} ${selectedCareFilter === key ? '✕' : ''}
                                </button>
                            `).join('')}
                        </div>
                    </div>

                    ${filtered.length === 0 ? `<div class="text-center py-16 bg-white rounded-3xl"><p class="text-stone-500 text-base">找不到符合條件的舊客紀錄</p></div>` : 
                        filtered.map(client => {
                            let totalSpent = client.records.reduce((sum, r) => sum + (Number(r.purchaseAmount) || 0), 0);
                            let latestRec = client.records[client.records.length - 1] || {};
                            let age = calculateAge(client.birthday);
                            let isExpanded = expandedClientId === client.id;

                            return `
                                <div class="bg-white p-5 rounded-3xl shadow-sm space-y-4">
                                    <div class="flex justify-between items-start">
                                        <div class="flex items-center space-x-3.5">
                                            <div class="w-12 h-12 rounded-full bg-rose-50 text-[#d4a3a3] font-bold text-lg flex items-center justify-center">${client.name.charAt(0)}</div>
                                            <div>
                                                <h3 class="font-bold text-stone-900 text-lg">${client.name} ${age ? `(${age}歲)` : ''}</h3>
                                                <span class="text-xs px-2.5 py-0.5 rounded-full border bg-rose-50 text-rose-900 border-rose-200 font-medium">共累積 ${client.records.length} 次紀錄</span>
                                            </div>
                                        </div>
                                        <div class="text-right">
                                            <span class="text-xs bg-stone-100 text-stone-700 px-3 py-1 rounded-full font-bold block mb-1">總分: ${latestRec.overallScore || '--'}分</span>
                                            <span class="text-xs font-bold text-rose-800 bg-rose-50 px-2.5 py-1 rounded-lg">累積消費: $${totalSpent.toLocaleString()}</span>
                                        </div>
                                    </div>

                                    ${isExpanded ? `
                                        <div class="space-y-3 pt-2">
                                            ${client.records.map((rec, rIdx) => `
                                                <div class="bg-stone-50 p-4 rounded-2xl space-y-2 text-xs sm:text-sm text-stone-700 border border-stone-200">
                                                    <div class="flex justify-between items-center pb-2 border-b border-stone-200">
                                                        <span class="font-bold text-rose-900">第 ${rIdx + 1} 次紀錄 ｜ 日期：${rec.date}</span>
                                                        <span class="bg-stone-200 px-2 py-0.5 rounded-md font-bold text-stone-800">總分: ${rec.overallScore || '--'}分</span>
                                                    </div>
                                                    <div><strong class="text-stone-900">服務項目：</strong> ${rec.serviceType || ''}</div>
                                                    <div><strong class="text-stone-900">膚質類型：</strong> ${rec.skinTypeChoice || ''}</div>
                                                    <div><strong class="text-stone-900">想改善問題：</strong> ${(rec.concerns || []).join('、')}</div>
                                                    <div><strong class="text-stone-900">保養/醫美：</strong> ${(rec.routine || []).join('、')}</div>
                                                    <div><strong class="text-stone-900">單次消費：</strong> ${rec.purchaseItem || ''} ($${(rec.purchaseAmount || 0).toLocaleString()})</div>
                                                    ${rec.photos && rec.photos.length > 0 ? `
                                                        <div class="flex gap-2 pt-1 flex-wrap">
                                                            ${rec.photos.map(pUrl => `<img src="${pUrl}" class="w-16 h-16 object-cover rounded-lg border border-stone-300 cursor-pointer" onclick="previewImage='${pUrl}'; render();" />`).join('')}
                                                        </div>
                                                    ` : ''}
                                                </div>
                                            `).join('')}
                                            <button onclick="expandedClientId=null; render();" class="w-full py-2 bg-stone-100 text-stone-600 rounded-xl font-bold text-xs">收起歷次紀錄 ▲</button>
                                        </div>
                                    ` : `
                                        <div class="bg-stone-50 p-3.5 rounded-2xl flex justify-between items-center text-sm">
                                            <div>
                                                <div><strong class="text-stone-900">最近膚質：</strong> ${latestRec.skinTypeChoice || '未填寫'}</div>
                                                <div><strong class="text-stone-900">最近消費：</strong> ${latestRec.purchaseItem || '無'} ($${(latestRec.purchaseAmount || 0).toLocaleString()})</div>
                                            </div>
                                            <button onclick="expandedClientId='${client.id}'; render();" class="text-xs bg-rose-50 text-rose-800 px-3 py-2 rounded-xl font-bold border border-rose-100">查看歷次 (${client.records.length}) ▼</button>
                                        </div>
                                    `}

                                    <div class="flex flex-wrap gap-2 text-sm font-medium">
                                        ${client.phone ? `<a href="tel:${client.phone}" class="px-3.5 py-2 rounded-xl bg-stone-100 text-stone-800">電話: ${client.phone}</a>` : ''}
                                        ${client.lineId ? `<a href="https://line.me/R/ti/p/~${client.lineId.trim().replace(/^@/, '')}" target="_blank" class="px-3.5 py-2 rounded-xl bg-rose-50 text-[#d4a3a3]">Line: @${client.lineId.trim().replace(/^@/, '')}</a>` : ''}
                                        ${client.ig ? `<a href="https://www.instagram.com/${client.ig.trim().replace(/^@/, '')}" target="_blank" class="px-3.5 py-2 rounded-xl bg-pink-50 text-[#d4a3a3]">IG: ${client.ig}</a>` : ''}
                                    </div>

                                    <div class="grid grid-cols-4 gap-2 pt-2 border-t border-dashed border-stone-200">
                                        ${['0day', '2day', '2week', '2month'].map((key, i) => {
                                            const care = client.careStatus || {};
                                            const isDone = care[key];
                                            return `
                                                <button type="button" onclick="let c=clients.find(x=>x.id==='${client.id}'); c.careStatus=c.careStatus||{}; c.careStatus['${key}']=!c.careStatus['${key}']; saveClients(); render(); showToast('關懷狀態已更新 ✨');" class="py-2 rounded-xl text-center text-xs font-bold transition-colors ${isDone ? 'bg-[#d4a3a3] text-white shadow-2xs' : 'bg-stone-100 text-stone-600'}">
                                                    ${['0天', '2天', '2週', '2個月'][i]} ${isDone ? '✓' : ''}
                                                </button>
                                            `;
                                        }).join('')}
                                    </div>
                                </div>
                            `;
                        }).join('')}
                </div>
            `;
        }

        function renderAnalytics() {
            let filtered = clients.filter(c => c.name.toLowerCase().includes(analyticsSearch.toLowerCase()) || (c.phone && c.phone.includes(analyticsSearch)));
            return `
                <div class="space-y-4">
                    <div class="bg-[#d4a3a3] text-white rounded-3xl p-5 shadow-sm space-y-3">
                        <h2 class="font-bold text-lg">公司測膚歷史檔案與對比專區</h2>
                        <p class="text-sm opacity-95">完整保留顧客歷次檢測與相簿成長紀錄</p>
                        <input type="text" value="${analyticsSearch}" oninput="analyticsSearch=this.value; render();" placeholder="快速搜尋要分析的顧客姓名..." class="w-full bg-white text-stone-800 rounded-2xl px-4 py-3 text-base outline-none placeholder:text-stone-400" />
                    </div>

                    ${filtered.length === 0 ? `<div class="text-center py-16 bg-white rounded-3xl"><p class="text-stone-500 text-base">找不到符合條件的顧客分析資料</p></div>` : 
                        filtered.map(client => {
                            let firstRec = client.records[0] || {};
                            let latest = client.records[client.records.length - 1] || {};
                            let totalSpent = client.records.reduce((sum, r) => sum + (Number(r.purchaseAmount) || 0), 0);
                            let allPhotos = [];
                            client.records.forEach(r => {
                                if (r.photos) r.photos.forEach(p => allPhotos.push({ url: p, date: r.date }));
                            });

                            return `
                                <div class="bg-white rounded-3xl p-6 shadow-sm space-y-4">
                                    <div class="flex justify-between items-start">
                                        <div>
                                            <h3 class="font-bold text-stone-900 text-lg">${client.name} (已累積 ${client.records.length} 次紀錄)</h3>
                                            <p class="text-sm text-stone-600">最近檢測：${latest.date || '無'} ｜ 綜合得分：<strong class="text-stone-900">${latest.overallScore || '--'} 分</strong></p>
                                        </div>
                                        <span class="text-xs font-bold text-rose-800 bg-rose-50 px-3 py-1.5 rounded-xl border border-rose-200">總消費: $${totalSpent.toLocaleString()}</span>
                                    </div>

                                    ${client.records.length >= 2 ? `
                                        <div class="bg-stone-50 p-4 rounded-2xl">
                                            <p class="text-center text-xs font-bold text-stone-700 mb-2">9大指標雷達圖：<span class="text-stone-400 mr-2">■ 第1次</span><span class="text-[#d4a3a3]">■ 最新</span></p>
                                            ${renderRadarSVG(firstRec.scores, latest.scores)}
                                        </div>
                                    ` : ''}

                                    <div>
                                        <p class="text-sm font-bold text-stone-800 mb-2.5">歷次測膚截圖與相簿 (${allPhotos.length} 張)：</p>
                                        ${allPhotos.length === 0 ? `<p class="text-sm text-stone-400 text-center py-3">尚無上傳相片</p>` : `
                                            <div class="grid grid-cols-3 gap-2.5">
                                                ${allPhotos.map(item => `
                                                    <div class="relative group cursor-pointer" onclick="previewImage='${item.url}'; render();">
                                                        <img src="${item.url}" class="w-full h-28 object-cover rounded-xl border border-stone-200" />
                                                        <span class="absolute bottom-1 right-1 bg-black/70 text-white text-[10px] px-2 py-0.5 rounded-md font-medium">${item.date}</span>
                                                    </div>
                                                `).join('')}
                                            </div>
                                        `}
                                    </div>
                                </div>
                            `;
                        }).join('')}
                </div>
            `;
        }

        render();
    </script>
</body>
</html>

