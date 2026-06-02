<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes">
    <title>DSI | Technical Consulting · Systems Integration</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Montserrat', 'Inter', -apple-system, system-ui, sans-serif;
            background-color: #0A0A0A;
            color: #FFFFFF;
            line-height: 1.5;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        /* Typography */
        h1 {
            font-size: 3rem;
            font-weight: 700;
            letter-spacing: -0.02em;
            margin-bottom: 1.5rem;
            line-height: 1.2;
        }

        h2 {
            font-size: 1.8rem;
            font-weight: 600;
            letter-spacing: -0.01em;
            margin-bottom: 2rem;
            color: #FFFFFF;
            border-left: 3px solid #FFFFFF;
            padding-left: 20px;
        }

        h3 {
            font-size: 1.25rem;
            font-weight: 600;
            margin-bottom: 1rem;
            color: #FFFFFF;
        }

        .section-subtitle {
            font-size: 0.9rem;
            text-transform: uppercase;
            letter-spacing: 2px;
            color: #888888;
            margin-bottom: 0.5rem;
        }

        /* Buttons */
        .btn {
            display: inline-block;
            padding: 12px 28px;
            border-radius: 0;
            text-decoration: none;
            font-weight: 500;
            transition: all 0.3s ease;
            cursor: pointer;
            border: 1px solid #FFFFFF;
            font-size: 0.9rem;
            background: transparent;
            color: #FFFFFF;
        }

        .btn-primary {
            background-color: #FFFFFF;
            color: #0A0A0A;
        }

        .btn-primary:hover {
            background-color: #CCCCCC;
            transform: translateY(-2px);
        }

        .btn-outline:hover {
            background-color: #FFFFFF;
            color: #0A0A0A;
        }

        /* Header */
        header {
            background-color: #0A0A0A;
            padding: 25px 0;
            position: sticky;
            top: 0;
            z-index: 100;
            border-bottom: 1px solid #222222;
        }

        .header-inner {
            display: flex;
            justify-content: space-between;
            align-items: flex-end;
            flex-wrap: wrap;
            gap: 20px;
        }

        .logo {
            text-decoration: none;
        }

        .logo-main {
            font-size: 2.2rem;
            font-weight: 800;
            letter-spacing: 8px;
            color: #FFFFFF;
            line-height: 1;
        }

        .logo-sub {
            font-size: 0.65rem;
            letter-spacing: 1.5px;
            color: #888888;
            margin-top: 5px;
        }

        .nav-links {
            display: flex;
            gap: 30px;
            flex-wrap: wrap;
            align-items: center;
        }

        .nav-links a {
            color: #FFFFFF;
            text-decoration: none;
            font-size: 0.9rem;
            font-weight: 500;
            letter-spacing: 0.5px;
            cursor: pointer;
            transition: color 0.3s;
        }

        .nav-links a:hover {
            color: #CCCCCC;
        }

        /* Sections */
        section {
            padding: 80px 0;
            border-bottom: 1px solid #1A1A1A;
        }

        /* Grids */
        .grid-2 {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 40px;
            margin-top: 30px;
        }

        .services-grid, .hubs-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 30px;
            margin-top: 30px;
        }

        .list-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 15px;
            margin-top: 20px;
        }

        /* Cards */
        .card, .service-card {
            background: #111111;
            border: 1px solid #222222;
            padding: 30px;
            transition: all 0.3s ease;
        }

        .service-card {
            cursor: pointer;
            text-align: center;
        }

        .card:hover, .service-card:hover {
            border-color: #444444;
            transform: translateY(-3px);
        }

        .service-emoji {
            font-size: 2rem;
            margin-bottom: 15px;
        }

        .hub-item {
            background: #111111;
            border: 1px solid #222222;
            padding: 15px;
            text-align: center;
            font-size: 0.9rem;
        }

        /* Lists */
        .simple-list {
            list-style: none;
            padding: 0;
        }
        .simple-list li {
            padding: 8px 0;
            border-bottom: 1px solid #1A1A1A;
        }
        .simple-list li:last-child {
            border-bottom: none;
        }

        /* Forms */
        input, textarea {
            width: 100%;
            padding: 14px;
            background: #111111;
            border: 1px solid #333333;
            border-radius: 0;
            color: #FFFFFF;
            font-size: 0.9rem;
            margin-bottom: 15px;
        }
        input:focus, textarea:focus {
            outline: none;
            border-color: #FFFFFF;
        }

        /* Tables */
        .offers-table {
            width: 100%;
            border-collapse: collapse;
            background: #111111;
            border: 1px solid #222222;
        }
        .offers-table th, .offers-table td {
            padding: 15px;
            text-align: left;
            border-bottom: 1px solid #222222;
        }
        .offers-table th {
            background: #1A1A1A;
            font-weight: 600;
        }

        /* Admin Panel */
        .admin-panel {
            background: #111111;
            border: 1px solid #222222;
            padding: 30px;
            margin-top: 30px;
        }

        /* Modal */
        .modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0,0,0,0.95);
            z-index: 1000;
            justify-content: center;
            align-items: center;
        }
        .modal-content {
            background: #111111;
            border: 1px solid #333333;
            max-width: 500px;
            width: 90%;
            padding: 40px;
            position: relative;
        }
        .modal-close {
            position: absolute;
            top: 15px;
            right: 20px;
            font-size: 28px;
            cursor: pointer;
            color: #888888;
        }
        .modal-close:hover {
            color: #FFFFFF;
        }

        /* Messages */
        .success-message, .error-message {
            position: fixed;
            bottom: 20px;
            right: 20px;
            padding: 15px 25px;
            background: #111111;
            border: 1px solid #333333;
            z-index: 2000;
            animation: fadeIn 0.3s;
        }
        .success-message { border-left: 3px solid #FFFFFF; }
        .error-message { border-left: 3px solid #FF4444; }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateX(50px); }
            to { opacity: 1; transform: translateX(0); }
        }

        /* Footer */
        footer {
            background: #0A0A0A;
            text-align: center;
            padding: 40px 0;
            font-size: 0.8rem;
            color: #666666;
        }

        /* Responsive */
        @media (max-width: 768px) {
            h1 { font-size: 2rem; }
            h2 { font-size: 1.5rem; }
            .header-inner { flex-direction: column; align-items: center; text-align: center; }
            .nav-links { justify-content: center; gap: 20px; }
            .grid-2, .services-grid, .hubs-grid, .list-grid {
                grid-template-columns: 1fr;
                gap: 20px;
            }
            .offers-table th, .offers-table td { padding: 10px; font-size: 0.8rem; }
        }
    </style>
</head>
<body>

<header>
    <div class="container header-inner">
        <div class="logo">
            <div class="logo-main">DSI</div>
            <div class="logo-sub">TECHNICAL CONSULTING · SYSTEMS INTEGRATION</div>
        </div>
        <div class="nav-links">
            <a onclick="showSection('home')">HOME</a>
            <a onclick="showSection('services')">SERVICES</a>
            <a onclick="showSection('offers')">OFFERS</a>
            <a onclick="showSection('contacts')">CONTACTS</a>
            <a id="adminLink" style="display:none;" onclick="showSection('admin')">ADMIN</a>
        </div>
    </div>
</header>

<main>
    <!-- HOME -->
    <section id="home-section">
        <div class="container">
            <h1>TECHNOLOGY.<br>PARTNERSHIP. INTEGRATION.</h1>
            <p style="font-size:1.2rem; color:#CCCCCC; max-width: 700px;">International platform for industrial and technological projects.</p>
            <div class="grid-2">
                <div class="card">
                    <h3>WHO WE ARE</h3>
                    <p style="color:#CCCCCC;">Team of technical consultants and project managers. Helping manufacturers, technology companies and investors launch complex projects in Europe and international markets.</p>
                </div>
                <div class="card">
                    <h3>OUR VALUE</h3>
                    <p style="color:#CCCCCC;">Reducing risks at the intersection of jurisdictions. Saving time and money through professional coordination and access to verified partners.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- SERVICES -->
    <section id="services-section" style="display:none;">
        <div class="container">
            <h2>WHAT WE DO</h2>
            <div class="services-grid">
                <div class="service-card" onclick="showServiceModal('audit')"><div class="service-emoji">📋</div><h3>TECHNICAL AUDIT</h3></div>
                <div class="service-card" onclick="showServiceModal('architecture')"><div class="service-emoji">🏗️</div><h3>INTEGRATION ARCHITECTURE</h3></div>
                <div class="service-card" onclick="showServiceModal('documentation')"><div class="service-emoji">📄</div><h3>TECHNICAL DOCUMENTATION</h3></div>
                <div class="service-card" onclick="showServiceModal('coordination')"><div class="service-emoji">🤝</div><h3>PROJECT COORDINATION</h3></div>
                <div class="service-card" onclick="showServiceModal('management')"><div class="service-emoji">📊</div><h3>PROJECT MANAGEMENT</h3></div>
                <div class="service-card" onclick="showServiceModal('quality')"><div class="service-emoji">🔍</div><h3>QUALITY SUPERVISION</h3></div>
            </div>

            <h2 style="margin-top: 60px;">WHAT WE HAVE TODAY</h2>
            <div class="list-grid">
                <div class="card">✓ Verified manufacturers base</div>
                <div class="card">✓ International partners network</div>
                <div class="card">✓ Companies ready for Europe</div>
                <div class="card">✓ Technology transfer capabilities</div>
                <div class="card">✓ Global business contacts</div>
                <div class="card">✓ Logistics partners across Europe</div>
            </div>

            <h2 style="margin-top: 60px;">FOR WHOM WE WORK</h2>
            <div class="list-grid">
                <div class="card">Manufacturing companies</div>
                <div class="card">Technology companies</div>
                <div class="card">Investors</div>
                <div class="card">Distributors</div>
                <div class="card">Industrial groups</div>
                <div class="card"><strong>END USERS</strong></div>
            </div>

            <h2 style="margin-top: 60px;">WHY CHOOSE US</h2>
            <div class="grid-2">
                <div class="card">✓ Verified suppliers and manufacturers</div>
                <div class="card">✓ Access to technology solutions</div>
            </div>

            <h2 style="margin-top: 60px;">LOGISTICS HUBS</h2>
            <div class="services-grid">
                <div class="hub-item"><strong>EUROPE</strong><br>Warsaw, Hamburg, Rotterdam</div>
                <div class="hub-item"><strong>TURKEY & MIDDLE EAST</strong><br>Istanbul, Dubai</div>
                <div class="hub-item"><strong>ASIA</strong><br>Singapore</div>
            </div>

            <h2 style="margin-top: 60px;">HOW WE WORK</h2>
            <div class="services-grid">
                <div class="hub-item">PROJECT ANALYSIS</div>
                <div class="hub-item">PARTNERS SELECTION</div>
                <div class="hub-item">AGREEMENT & EVALUATION</div>
                <div class="hub-item">PROJECT IMPLEMENTATION</div>
                <div class="hub-item">SUPPORT & DEVELOPMENT</div>
            </div>
        </div>
    </section>

    <!-- OFFERS -->
    <section id="offers-section" style="display:none;">
        <div class="container">
            <h2>OFFERS</h2>
            <div id="offersAccessArea">
                <div id="passwordPrompt">
                    <p style="margin-bottom: 20px;">🔒 This section is password protected</p>
                    <input type="password" id="accessPassword" placeholder="Enter password" style="max-width: 300px;">
                    <button id="submitPasswordBtn" class="btn">LOGIN</button>
                </div>
                <div id="offersListArea" style="display:none;">
                    <div id="offersListContainer"><p>Loading...</p></div>
                    <button id="logoutOffersBtn" class="btn btn-outline" style="margin-top: 30px;">LOGOUT</button>
                </div>
            </div>
        </div>
    </section>

    <!-- CONTACTS -->
    <section id="contacts-section" style="display:none;">
        <div class="container">
            <h2>CONTACTS</h2>
            <div class="grid-2">
                <div class="card">
                    <h3>TELEGRAM</h3>
                    <p><a href="https://t.me/def_integrator" style="color:#FFFFFF; text-decoration:underline;">@def_integrator</a></p>
                    <h3 style="margin-top: 20px;">EMAIL</h3>
                    <p>group.strag@gmail.com</p>
                </div>
                <div class="card">
                    <h3>OFFICE</h3>
                    <p>Warsaw, Poland</p>
                    <p style="margin-top: 20px; font-size:0.8rem; color:#888888;">European platform for international projects</p>
                </div>
            </div>
        </div>
    </section>

    <!-- ADMIN PANEL -->
    <section id="admin-section" style="display:none;">
        <div class="container">
            <h2>ADMIN PANEL</h2>
            <div id="adminAuth">
                <input type="password" id="adminPass" placeholder="Master password" style="max-width: 300px;">
                <button id="adminLoginBtn" class="btn">LOGIN</button>
            </div>
            <div id="adminPanel" style="display:none;">
                <div class="admin-panel">
                    <h3>📤 UPLOAD OFFER</h3>
                    <input type="text" id="offerTitle" placeholder="Offer title / company name">
                    <textarea id="offerDesc" rows="2" placeholder="Short description"></textarea>
                    <input type="file" id="offerFile">
                    <button id="uploadOfferBtn" class="btn btn-primary">UPLOAD</button>
                </div>
                <div class="admin-panel">
                    <h3>📋 OFFERS LIST</h3>
                    <div id="adminOffersList"></div>
                </div>
                <div class="admin-panel">
                    <h3>💾 DATA MANAGEMENT</h3>
                    <button id="backupBtn" class="btn btn-outline">DOWNLOAD BACKUP</button>
                    <button id="clearDataBtn" class="btn btn-outline" style="margin-left: 15px; border-color:#FF4444; color:#FF4444;">CLEAR ALL</button>
                </div>
            </div>
        </div>
    </section>
</main>

<footer>
    <div class="container">
        <p>© 2025 DSI — Technical Consulting & Systems Integration. All rights reserved.</p>
    </div>
</footer>

<!-- MODAL FOR SERVICES -->
<div id="serviceModal" class="modal">
    <div class="modal-content">
        <span class="modal-close" onclick="closeModal()">&times;</span>
        <h3 id="modalTitle"></h3>
        <div id="modalBody" style="margin-top: 20px; color:#CCCCCC;"></div>
    </div>
</div>

<script>
    // ==================== CONFIGURATION ====================
    const OFFER_PASSWORD = "DSIntegro2000";
    const ADMIN_PASSWORD = "Integraofer2026";

    // Service descriptions
    const serviceDescriptions = {
        audit: {
            title: "TECHNICAL AUDIT",
            body: "<strong>What's included:</strong><ul style='margin-top:10px; margin-left:20px;'><li>Analysis of existing infrastructure</li><li>Compatibility assessment</li><li>Risk identification</li><li>Report with recommendations</li></ul>"
        },
        architecture: {
            title: "INTEGRATION ARCHITECTURE",
            body: "<strong>What's included:</strong><ul style='margin-top:10px; margin-left:20px;'><li>System interaction design</li><li>Protocols and interfaces selection</li><li>Technical specifications development</li><li>Manufacturers coordination</li></ul>"
        },
        documentation: {
            title: "TECHNICAL DOCUMENTATION",
            body: "<strong>What's included:</strong><ul style='margin-top:10px; margin-left:20px;'><li>Project documentation</li><li>Installation instructions</li><li>Operation manuals</li><li>Equipment registry</li></ul>"
        },
        coordination: {
            title: "PROJECT COORDINATION",
            body: "<strong>What's included:</strong><ul style='margin-top:10px; margin-left:20px;'><li>Contractors interaction</li><li>Deadlines control</li><li>Status meetings</li><li>Change management</li></ul>"
        },
        management: {
            title: "PROJECT MANAGEMENT",
            body: "<strong>What's included:</strong><ul style='margin-top:10px; margin-left:20px;'><li>Full cycle management</li><li>Roadmap development</li><li>Budgeting and cost control</li><li>Team management</li></ul>"
        },
        quality: {
            title: "QUALITY SUPERVISION",
            body: "<strong>What's included:</strong><ul style='margin-top:10px; margin-left:20px;'><li>Testing plan development</li><li>Requirements compliance check</li><li>Security audit</li><li>Acceptance certificates</li></ul>"
        }
    };

    // ==================== STORAGE ====================
    if(!localStorage.getItem('dsi_offers')) {
        localStorage.setItem('dsi_offers', JSON.stringify([{
            id: Date.now(),
            title: "DEMO OFFER",
            desc: "Test offer to verify system operation",
            fileName: "demo.txt",
            fileData: "data:text/plain;base64,SGVsbG8hIFRoaXMgaXMgYSBkZW1vIG9mZmVyLg==",
            date: new Date().toLocaleDateString()
        }]));
    }
    if(!localStorage.getItem('dsi_accessRequests')) {
        localStorage.setItem('dsi_accessRequests', JSON.stringify([]));
    }

    function loadOffers() { return JSON.parse(localStorage.getItem('dsi_offers')); }
    function saveOffers(offers) { localStorage.setItem('dsi_offers', JSON.stringify(offers)); }

    // ==================== NAVIGATION ====================
    function showSection(sectionName) {
        const sections = ['home', 'services', 'offers', 'contacts', 'admin'];
        sections.forEach(name => {
            const el = document.getElementById(`${name}-section`);
            if(el) el.style.display = 'none';
        });
        const active = document.getElementById(`${sectionName}-section`);
        if(active) active.style.display = 'block';
        if(sectionName === 'offers') checkOffersAccess();
        if(sectionName === 'admin') checkAdminAuth();
    }

    // ==================== OFFERS (CLIENT SIDE) ====================
    function renderOffersList() {
        const offers = loadOffers();
        const container = document.getElementById('offersListContainer');
        if(!offers.length) { container.innerHTML = '<p>📭 No offers available</p>'; return; }
        let html = '<table class="offers-table">';
        html += '<tr><th>TITLE</th><th>DESCRIPTION</th><th>DATE</th><th></th></tr>';
        offers.forEach(o => {
            html += `<tr>
                        <td>${escapeHtml(o.title)}</td>
                        <td>${escapeHtml(o.desc || '')}</td>
                        <td>${o.date || ''}</td>
                        <td><a href="${o.fileData}" download="${o.fileName}" class="btn" style="padding:5px 15px;">DOWNLOAD</a></td>
                     </tr>`;
        });
        container.innerHTML = html + '</table>';
    }

    function checkOffersAccess() {
        if(sessionStorage.getItem('offersAccess') === 'true') {
            document.getElementById('passwordPrompt').style.display = 'none';
            document.getElementById('offersListArea').style.display = 'block';
            renderOffersList();
        } else {
            document.getElementById('passwordPrompt').style.display = 'block';
            document.getElementById('offersListArea').style.display = 'none';
        }
    }

    // ==================== ADMIN PANEL ====================
    function renderAdminOffers() {
        const offers = loadOffers();
        const container = document.getElementById('adminOffersList');
        if(!offers.length) { container.innerHTML = '<p>📭 No offers uploaded</p>'; return; }
        let html = '<table class="offers-table">';
        html += '<tr><th>TITLE</th><th>FILE</th><th></th></tr>';
        offers.forEach((o, i) => {
            html += `<tr>
                        <td>${escapeHtml(o.title)}</td>
                        <td>${o.fileName}</td>
                        <td><button onclick="deleteOffer(${i})" class="btn" style="padding:5px 15px; border-color:#FF4444; color:#FF4444;">DELETE</button></td>
                     </tr>`;
        });
        container.innerHTML = html + '</table>';
    }

    window.deleteOffer = (idx) => {
        if(confirm('Delete this offer?')) {
            let offers = loadOffers();
            offers.splice(idx, 1);
            saveOffers(offers);
            renderAdminOffers();
            if(sessionStorage.getItem('offersAccess') === 'true') renderOffersList();
            showMessage('Offer deleted', 'success');
        }
    };

    function checkAdminAuth() {
        if(sessionStorage.getItem('adminAuth') === 'true') {
            document.getElementById('adminAuth').style.display = 'none';
            document.getElementById('adminPanel').style.display = 'block';
            renderAdminOffers();
            document.getElementById('adminLink').style.display = 'inline-block';
        } else {
            document.getElementById('adminAuth').style.display = 'block';
            document.getElementById('adminPanel').style.display = 'none';
        }
    }

    // ==================== MODAL ====================
    function showServiceModal(type) {
        const data = serviceDescriptions[type];
        if(data) {
            document.getElementById('modalTitle').innerHTML = data.title;
            document.getElementById('modalBody').innerHTML = data.body;
            document.getElementById('serviceModal').style.display = 'flex';
        }
    }
    function closeModal() { document.getElementById('serviceModal').style.display = 'none'; }
    window.onclick = function(e) { if(e.target === document.getElementById('serviceModal')) closeModal(); }

    // ==================== MESSAGES ====================
    function showMessage(text, type) {
        const div = document.createElement('div');
        div.className = type === 'success' ? 'success-message' : 'error-message';
        div.textContent = text;
        document.body.appendChild(div);
        setTimeout(() => div.remove(), 3000);
    }

    function escapeHtml(str) {
        if(!str) return '';
        return str.replace(/[&<>]/g, m => m === '&' ? '&amp;' : m === '<' ? '&lt;' : '&gt;');
    }

    // ==================== EVENT LISTENERS ====================
    document.getElementById('submitPasswordBtn')?.addEventListener('click', () => {
        if(document.getElementById('accessPassword').value === OFFER_PASSWORD) {
            sessionStorage.setItem('offersAccess', 'true');
            checkOffersAccess();
            showMessage('Access granted', 'success');
        } else showMessage('Wrong password', 'error');
    });

    document.getElementById('logoutOffersBtn')?.addEventListener('click', () => {
        sessionStorage.removeItem('offersAccess');
        checkOffersAccess();
        showMessage('Logged out', 'success');
    });

    document.getElementById('adminLoginBtn')?.addEventListener('click', () => {
        if(document.getElementById('adminPass').value === ADMIN_PASSWORD) {
            sessionStorage.setItem('adminAuth', 'true');
            checkAdminAuth();
            showMessage('Welcome to admin panel', 'success');
        } else showMessage('Wrong master password', 'error');
    });

    document.getElementById('uploadOfferBtn')?.addEventListener('click', () => {
        const title = document.getElementById('offerTitle').value;
        const desc = document.getElementById('offerDesc').value;
        const file = document.getElementById('offerFile').files[0];
        if(!title || !file) { showMessage('Fill title and select file', 'error'); return; }
        const reader = new FileReader();
        reader.onload = (e) => {
            const offers = loadOffers();
            offers.push({
                id: Date.now(),
                title: title,
                desc: desc,
                fileName: file.name,
                fileData: e.target.result,
                date: new Date().toLocaleDateString()
            });
            saveOffers(offers);
            document.getElementById('offerTitle').value = '';
            document.getElementById('offerDesc').value = '';
            document.getElementById('offerFile').value = '';
            renderAdminOffers();
            if(sessionStorage.getItem('offersAccess') === 'true') renderOffersList();
            showMessage('Offer uploaded', 'success');
        };
        reader.readAsDataURL(file);
    });

    document.getElementById('backupBtn')?.addEventListener('click', () => {
        const data = { offers: loadOffers(), accessRequests: [] };
        const blob = new Blob([JSON.stringify(data)], {type:'application/json'});
        const a = document.createElement('a');
        a.href = URL.createObjectURL(blob);
        a.download = `dsi_backup_${Date.now()}.json`;
        a.click();
        showMessage('Backup downloaded', 'success');
    });

    document.getElementById('clearDataBtn')?.addEventListener('click', () => {
        if(confirm('WARNING! This will delete ALL offers. Continue?')) {
            saveOffers([]);
            renderAdminOffers();
            if(sessionStorage.getItem('offersAccess') === 'true') renderOffersList();
            showMessage('All offers deleted', 'success');
        }
    });

    // Start
    showSection('home');
</script>
</body>
</html>
