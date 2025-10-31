# file-D-Komisi_Tao_Zhe-DompetNEW.html
Komisi_Tao_Zhe
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sistem Dompet Digital</title>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">
    <style>
        /* 1. VARIABEL CSS */
        :root {
            --color-background: #1e1e1e;
            --color-card: #2a2a2a;
            --color-text: #e0e0e0;
            --color-primary: #00ff99; /* Neon Green (Aksen Utama & Income) */
            --color-secondary: #ffcc00; /* Kuning (Aksen Sekunder) */
            --color-expense: #ff4d4d; /* Merah untuk pengeluaran */
            --color-income: var(--color-primary); /* Menggunakan primary untuk income */
            --color-border: #3c3c3c;
            --color-shadow: rgba(0, 0, 0, 0.4);
        }

        /* 2. GLOBAL STYLES */
        body {
            font-family: 'Poppins', sans-serif;
            background-color: var(--color-background);
            color: var(--color-text);
            margin: 0;
            padding: 20px;
            display: flex;
            justify-content: center;
            align-items: flex-start;
            min-height: 100vh;
        }

        .container {
            width: 100%;
            max-width: 900px;
            display: grid;
            grid-template-columns: 1fr;
            gap: 20px;
        }

        @media (min-width: 768px) {
            .container {
                grid-template-columns: 2fr 1fr;
            }
            .main-content {
                order: 1;
            }
            .sidebar {
                order: 2;
            }
        }

        h1, h2, h3 {
            color: var(--color-primary);
            font-weight: 700;
            margin-top: 0;
        }

        /* 3. LAYOUT DOMPET & CARD STYLES */
        .card {
            background-color: var(--color-card);
            border-radius: 15px;
            padding: 20px;
            box-shadow: 0 4px 15px var(--color-shadow);
            border: 1px solid var(--color-border);
        }

        .wallet-balance {
            text-align: center;
            margin-bottom: 20px;
            background: linear-gradient(135deg, #1c1c1c, #333333);
            padding: 30px 20px;
            border-radius: 15px;
            /* Warna saldo diatur oleh JS, border tetap primary */
            border: 2px solid var(--color-primary); 
        }

        .wallet-balance h3 {
            color: var(--color-text);
            margin-bottom: 5px;
            font-weight: 300;
        }

        .balance-amount {
            font-size: 3em;
            font-weight: 700;
            /* Warna saldo diatur oleh JS di updateBalanceDisplay() */
            text-shadow: 0 0 10px rgba(0, 255, 153, 0.5); /* Shadow tetap hijau */
        }

        .section-title {
            color: var(--color-primary);
            border-bottom: 2px solid var(--color-border);
            padding-bottom: 10px;
            margin-bottom: 15px;
            font-weight: 600;
        }

        /* 4. LIST STYLES */
        .data-list {
            list-style: none;
            padding: 0;
            margin: 0;
        }

        .data-list li {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 10px 0;
            border-bottom: 1px dashed var(--color-border);
            font-size: 0.95em;
        }

        .data-list li:last-child {
            border-bottom: none;
        }

        .data-list li span:first-child {
            font-weight: 400;
        }

        /* 5. WARNA UANG MASUK DAN KELUAR (PENTING!) */
        
        /* HIJAU NEON untuk Income/Masuk dan Saldo Positif */
        .income {
            color: var(--color-income) !important; 
            font-weight: 700;
            text-shadow: 0 0 5px rgba(0, 255, 153, 0.2);
        }

        /* MERAH untuk Expense/Keluar dan Saldo Negatif */
        .expense {
            color: var(--color-expense) !important;
            font-weight: 700;
            text-shadow: 0 0 5px rgba(255, 77, 77, 0.2);
        }
        
        /* 6. FORM STYLES */
        .transaction-form label {
            display: block;
            margin-bottom: 5px;
            font-weight: 600;
        }

        .transaction-form input[type="number"],
        .transaction-form input[type="text"],
        .transaction-form select {
            width: 100%;
            padding: 10px;
            margin-bottom: 15px;
            border: 1px solid var(--color-border);
            border-radius: 8px;
            background-color: #333;
            color: var(--color-text);
            box-sizing: border-box;
            appearance: none;
        }

        .transaction-form button {
            background-color: var(--color-primary);
            color: var(--color-background);
            padding: 10px 15px;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            font-weight: 700;
            width: 100%;
            transition: background-color 0.3s, transform 0.1s;
        }

        .transaction-form button:hover {
            background-color: #00e685;
            transform: translateY(-1px);
        }

        /* 7. HISTORY LIST STYLES */
        .history-list {
            max-height: 400px;
            overflow-y: auto;
        }

        .history-list li {
            display: grid;
            grid-template-columns: 1fr auto;
            align-items: center;
        }

        .history-description {
            display: block;
            font-size: 0.8em;
            color: #b0b0b0;
        }
    </style>
</head>
<body>

<div class="container">
    <div class="main-content">
        <div class="wallet-balance">
            <h3>SALDO SAAT INI</h3>
            <div id="currentBalance" class="balance-amount">Rp 0</div>
        </div>

        <div class="card">
            <h2 class="section-title">📝 Transaksi Baru</h2>
            <form id="transactionForm" class="transaction-form">
                <label for="amount">Jumlah (Rp)</label>
                <input type="number" id="amount" placeholder="Contoh: 50000" required>

                <label for="type">Tipe Transaksi</label>
                <select id="type" required>
                    <option value="deposit">Uang Masuk (Deposit)</option>
                    <option value="withdrawal">Uang Keluar (Penarikan)</option>
                    <option value="personal_income">Dana Masuk Pribadi</option>
                    <option value="personal_withdraw">Dana Keluar Pribadi</option>
                </select>

                <label for="description">Deskripsi</label>
                <input type="text" id="description" placeholder="Contoh: Gaji Bulanan atau Beli Kopi" required>
                
                <label for="sharePercentage">Persentase Pembagian Otomatis (%)</label>
                <input type="number" id="sharePercentage" value="30" min="0" max="100" required>


                <button type="submit">Catat Transaksi</button>
            </form>
        </div>

        <div class="card">
            <h2 class="section-title">📊 Ringkasan Bulanan</h2>
            <ul id="monthlySummaryList" class="data-list">
                <li>Total Dana Masuk <span id="totalIncome" class="income">Rp 0</span></li>
                <li>Total Dana Keluar <span id="totalExpense" class="expense">Rp 0</span></li>
                <li>Total Dana Masuk Pribadi <span id="totalPersonalIncome" class="income">Rp 0</span></li>
                <li>Total Dana Keluar Pribadi <span id="totalPersonalWithdraw" class="expense">Rp 0</span></li>
                <li>Saldo Bersih Bulan Ini <span id="netBalance">Rp 0</span></li>
            </ul>
        </div>
    </div>

    <div class="sidebar">
        <div class="card">
            <h2 class="section-title">💰 Detail Pembagian Terakhir</h2>
            <ul id="distributionList" class="data-list">
                <li>Persentase Pembagian <span id="lastSharePercent">0%</span></li>
                <li>Jumlah Pembagian Otomatis <span id="lastShareAmount" class="expense">Rp 0</span></li>
                <li>Sisa Dana Setelah Pembagian <span id="lastRemainingAmount" class="income">Rp 0</span></li>
            </ul>
        </div>
        
        <div class="card">
            <h2 class="section-title">📜 Riwayat Transaksi</h2>
            <ul id="historyList" class="data-list history-list">
                </ul>
        </div>
    </div>
</div>

<script>
    // 1. STATE MANAGEMENT
    let balance = 0;
    // Data disimpan di localStorage (bukan spreadsheet)
    let transactionHistory = JSON.parse(localStorage.getItem('transactionHistory')) || []; 
    let lastDistribution = JSON.parse(localStorage.getItem('lastDistribution')) || {};

    // 2. DOM ELEMENTS
    const balanceEl = document.getElementById('currentBalance');
    const form = document.getElementById('transactionForm');
    const amountInput = document.getElementById('amount');
    const typeInput = document.getElementById('type');
    const descriptionInput = document.getElementById('description');
    const sharePercentageInput = document.getElementById('sharePercentage');
    const historyListEl = document.getElementById('historyList');
    
    // Ringkasan Bulanan
    const totalIncomeEl = document.getElementById('totalIncome');
    const totalExpenseEl = document.getElementById('totalExpense');
    const totalPersonalIncomeEl = document.getElementById('totalPersonalIncome');
    const totalPersonalWithdrawEl = document.getElementById('totalPersonalWithdraw');
    const netBalanceEl = document.getElementById('netBalance');

    // Detail Pembagian
    const lastSharePercentEl = document.getElementById('lastSharePercent');
    const lastShareAmountEl = document.getElementById('lastShareAmount');
    const lastRemainingAmountEl = document.getElementById('lastRemainingAmount');


    // 3. HELPER FUNCTIONS
    const formatRupiah = (number) => {
        return new Intl.NumberFormat('id-ID', {
            style: 'currency',
            currency: 'IDR',
            minimumFractionDigits: 0
        }).format(number);
    };
    
    // Mendapatkan bulan dan tahun saat ini (untuk Ringkasan Bulanan)
    const getCurrentMonthYear = () => {
        const now = new Date();
        return `${now.getFullYear()}-${now.getMonth()}`;
    };

    // 4. CORE UPDATE FUNCTIONS

    const updateBalanceDisplay = () => {
        balance = transactionHistory.reduce((total, item) => {
            let amount = item.amount;
            if (item.type === 'withdrawal' || item.type === 'auto_share' || item.type === 'personal_withdraw') {
                amount = -amount;
            }
            return total + amount;
        }, 0);
        
        balanceEl.textContent = formatRupiah(balance);
        
        // Atur warna Saldo Saat Ini
        balanceEl.classList.remove('income', 'expense');
        if (balance >= 0) {
            balanceEl.classList.add('income'); // HIJAU NEON
        } else {
            balanceEl.classList.add('expense'); // MERAH
        }
    };

    const updateHistoryList = () => {
        historyListEl.innerHTML = ''; // Kosongkan daftar
        
        // Tampilkan 10 transaksi terakhir (dari yang paling baru)
        transactionHistory.slice().reverse().forEach(item => {
            const li = document.createElement('li');
            const date = new Date(item.timestamp).toLocaleDateString('id-ID');
            
            let symbol = '';
            let amountText = formatRupiah(item.amount);
            let description = item.description;
            let amountClass = ''; // Untuk penentuan warna
            
            if (item.type === 'deposit' || item.type === 'personal_income') {
                symbol = '+';
                amountClass = 'income'; // HIJAU NEON
            } else if (item.type === 'withdrawal' || item.type === 'auto_share' || item.type === 'personal_withdraw') {
                symbol = '-';
                amountClass = 'expense'; // MERAH
                
                if (item.type === 'auto_share') {
                    description = `Pembagian Otomatis (${item.sharePercent}%)`;
                }
            }

            li.innerHTML = `
                <span class="history-description">${description} (${date})</span>
                <span class="${amountClass}">${symbol} ${amountText.replace('Rp', '')}</span>
            `;
            
            historyListEl.appendChild(li);
        });
    };
    
    const updateMonthlySummary = () => {
        const currentMonthYear = getCurrentMonthYear();
        let income = 0;
        let expense = 0;
        let personalIncome = 0;
        let personalWithdraw = 0;
        
        transactionHistory.forEach(item => {
            const itemMonthYear = `${new Date(item.timestamp).getFullYear()}-${new Date(item.timestamp).getMonth()}`;
            
            if (itemMonthYear === currentMonthYear) {
                switch (item.type) {
                    case 'deposit':
                        income += item.amount;
                        break;
                    case 'auto_share':
                    case 'withdrawal':
                        expense += item.amount;
                        break;
                    case 'personal_income':
                        personalIncome += item.amount;
                        break;
                    case 'personal_withdraw':
                        personalWithdraw += item.amount;
                        break;
                }
            }
        });
        
        const netBalance = (income + personalIncome) - (expense + personalWithdraw);

        // Memastikan warna pada ringkasan bulanan
        totalIncomeEl.textContent = formatRupiah(income);
        totalExpenseEl.textContent = formatRupiah(expense);
        totalPersonalIncomeEl.textContent = formatRupiah(personalIncome);
        totalPersonalWithdrawEl.textContent = formatRupiah(personalWithdraw);
        
        // Saldo Bersih Bulan Ini
        netBalanceEl.textContent = formatRupiah(netBalance);
        netBalanceEl.classList.remove('income', 'expense');
        if (netBalance >= 0) {
            netBalanceEl.classList.add('income');
        } else {
            netBalanceEl.classList.add('expense');
        }
    };
    
    const updateDistributionDisplay = () => {
        if (lastDistribution && lastDistribution.sharePercent) {
            lastSharePercentEl.textContent = `${lastDistribution.sharePercent}%`;
            lastShareAmountEl.textContent = formatRupiah(lastDistribution.shareAmount);
            lastRemainingAmountEl.textContent = formatRupiah(lastDistribution.remainingAmount);
            
            // Memastikan warna di detail pembagian:
            lastShareAmountEl.classList.remove('income');
            lastShareAmountEl.classList.add('expense'); // Jumlah Pembagian Selalu MERAH
            
            lastRemainingAmountEl.classList.remove('expense');
            lastRemainingAmountEl.classList.add('income'); // Sisa Dana Selalu HIJAU
        } else {
            lastSharePercentEl.textContent = '0%';
            lastShareAmountEl.textContent = formatRupiah(0);
            lastRemainingAmountEl.textContent = formatRupiah(0);
        }
    };

    const saveState = () => {
        // Menyimpan data di browser (bukan spreadsheet)
        localStorage.setItem('transactionHistory', JSON.stringify(transactionHistory));
        localStorage.setItem('lastDistribution', JSON.stringify(lastDistribution));
    };

    const renderAll = () => {
        updateBalanceDisplay();
        updateHistoryList();
        updateMonthlySummary();
        updateDistributionDisplay();
    };


    // 5. EVENT HANDLERS
    form.addEventListener('submit', (e) => {
        e.preventDefault();
        
        const amount = parseInt(amountInput.value);
        const type = typeInput.value;
        const description = descriptionInput.value;
        const sharePercentage = parseInt(sharePercentageInput.value) || 0;

        if (isNaN(amount) || amount <= 0) {
            alert('Jumlah harus angka positif.');
            return;
        }
        
        // 1. Catat Transaksi Utama
        const mainTransaction = {
            id: Date.now(),
            amount,
            type,
            description,
            timestamp: new Date().toISOString()
        };
        transactionHistory.push(mainTransaction);
        
        let remainingAmount = amount;
        let shareAmount = 0;
        
        // 2. Lakukan Pembagian Otomatis hanya untuk 'deposit'
        if (type === 'deposit' && sharePercentage > 0 && sharePercentage <= 100) {
            
            shareAmount = Math.floor(amount * (sharePercentage / 100));
            remainingAmount = amount - shareAmount;
            
            // Catat Transaksi Pembagian (Auto Share)
            const shareTransaction = {
                id: Date.now() + 1,
                amount: shareAmount,
                type: 'auto_share',
                description: `Pembagian Otomatis ${sharePercentage}%`,
                sharePercent: sharePercentage,
                timestamp: new Date().toISOString()
            };
            transactionHistory.push(shareTransaction);
            
            // Update Detail Pembagian Terakhir
            lastDistribution = {
                sharePercent: sharePercentage,
                shareAmount: shareAmount,
                remainingAmount: remainingAmount,
                timestamp: new Date().toISOString()
            };
            
        } else if (type === 'deposit') {
            // Jika deposit tanpa pembagian
            lastDistribution = {
                sharePercent: 0,
                shareAmount: 0,
                remainingAmount: amount,
                timestamp: new Date().toISOString()
            };
        }


        // Bersihkan form
        form.reset();
        sharePercentageInput.value = 30; // Kembalikan default
        
        // Perbarui tampilan dan simpan data
        saveState();
        renderAll();
        
        alert(`Transaksi ${type.replace('_', ' ')} berhasil dicatat!`);
    });


    // 6. INITIAL LOAD
    document.addEventListener('DOMContentLoaded', renderAll);
</script>

</body>
</html>
