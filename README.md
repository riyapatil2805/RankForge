<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>RankForge</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            min-height: 100vh;
            background: 
                linear-gradient(45deg, #FF6B6B, #4ECDC4, #45B7D1, #F9CA24, #F0932B, #6C5CE7, #00D2D3),
                linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            background-size: 400% 400%, cover;
            background-position: center, center;
            animation: gradientBG 8s ease infinite;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            color: white;
            position: relative;
            overflow: hidden;
        }

        body::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background-image: 
                radial-gradient(circle at 20% 80%, rgba(120,119,198,0.3) 0%, transparent 50%),
                radial-gradient(circle at 80% 20%, rgba(255,119,198,0.3) 0%, transparent 50%),
                radial-gradient(circle at 40% 40%, rgba(120,219,255,0.3) 0%, transparent 50%),
                radial-gradient(circle at 60% 60%, rgba(255,255,120,0.3) 0%, transparent 50%);
            animation: float 20s ease-in-out infinite;
            z-index: -1;
        }

        @keyframes gradientBG {
            0% { background-position: 0% 50%, center; }
            50% { background-position: 100% 50%, center; }
            100% { background-position: 0% 50%, center; }
        }

        @keyframes float {
            0%, 100% { transform: translateY(0px) rotate(0deg); }
            33% { transform: translateY(-20px) rotate(120deg); }
            66% { transform: translateY(20px) rotate(240deg); }
        }

        .container {
            text-align: center;
            background: rgba(255, 255, 255, 0.2);
            backdrop-filter: blur(20px);
            border-radius: 30px;
            padding: 60px 40px;
            box-shadow: 
                0 30px 60px rgba(0, 0, 0, 0.4),
                inset 0 1px 0 rgba(255, 255, 255, 0.3);
            border: 2px solid rgba(255, 255, 255, 0.4);
            max-width: 850px;
            width: 90%;
            position: relative;
            z-index: 1;
        }

        .logo {
            font-family: 'Times New Roman', Times, serif;
            font-size: 4.5rem;
            font-weight: 900;
            color: #000000;
            text-shadow: 
                4px 4px 8px rgba(255,255,255,0.8),
                -2px -2px 4px rgba(0,0,0,0.3);
            margin-bottom: 15px;
            letter-spacing: 4px;
            position: relative;
        }

        .logo::after {
            content: '';
            position: absolute;
            bottom: -10px;
            left: 50%;
            transform: translateX(-50%);
            width: 80%;
            height: 4px;
            background: linear-gradient(90deg, #FF6B6B, #4ECDC4, #F9CA24);
            border-radius: 2px;
            animation: glowLine 2s ease-in-out infinite alternate;
        }

        @keyframes glowLine {
            0% { box-shadow: 0 0 5px #FF6B6B; }
            100% { box-shadow: 0 0 20px #F9CA24; }
        }

        .subtitle {
            font-size: 1.5rem;
            margin-bottom: 45px;
            color: #000000;
            font-weight: 500;
            letter-spacing: 1px;
        }

        .form-row {
            display: flex;
            gap: 30px;
            justify-content: center;
            margin-bottom: 45px;
            flex-wrap: wrap;
        }

        .form-group {
            flex: 1;
            min-width: 280px;
            position: relative;
        }

        label {
            display: block;
            margin-bottom: 15px;
            font-size: 1.25rem;
            font-weight: 700;
            color: #fff;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.5);
        }

        select {
            width: 100%;
            padding: 20px 30px;
            font-size: 1.15rem;
            border: 3px solid transparent;
            border-radius: 20px;
            background: linear-gradient(145deg, rgba(255,255,255,0.95), rgba(255,255,255,0.85));
            backdrop-filter: blur(20px);
            box-shadow: 
                0 15px 40px rgba(0, 0, 0, 0.3),
                inset 0 3px 10px rgba(255,255,255,0.6);
            color: #1a1a2e;
            cursor: pointer;
            transition: all 0.4s cubic-bezier(0.68, -0.55, 0.265, 1.55);
            appearance: none;
            background-image: url("data:image/svg+xml,%3csvg xmlns='http://www.w3.org/2000/svg' fill='none' viewBox='0 0 20 20'%3e%3cpath stroke='%23FF6B6B' stroke-linecap='round' stroke-linejoin='round' stroke-width='2.5' d='m6 8 4 4 4-4'/%3e%3c/svg%3e");
            background-position: right 20px center;
            background-repeat: no-repeat;
            background-size: 22px;
            padding-right: 70px;
            font-weight: 600;
        }

        select:hover {
            transform: translateY(-6px) scale(1.03);
            box-shadow: 
                0 25px 60px rgba(255, 107, 107, 0.5),
                inset 0 3px 10px rgba(255,255,255,0.8);
            border-color: rgba(255, 107, 107, 0.8);
        }

        select:focus {
            outline: none;
            box-shadow: 
                0 0 0 5px rgba(255, 107, 107, 0.6),
                0 25px 60px rgba(255, 107, 107, 0.5);
            transform: translateY(-6px) scale(1.03);
            border-color: #FF6B6B;
        }

        .submit-btn {
            background: linear-gradient(45deg, #FF6B6B, #4ECDC4, #45B7D1, #F9CA24, #FF8E53);
            background-size: 400% 400%;
            color: white;
            border: none;
            padding: 22px 60px;
            font-size: 1.4rem;
            font-weight: 800;
            border-radius: 60px;
            cursor: pointer;
            transition: all 0.4s ease;
            box-shadow: 0 20px 50px rgba(255, 107, 107, 0.6);
            text-transform: uppercase;
            letter-spacing: 2.5px;
            animation: gradientShift 3s ease infinite;
            position: relative;
            overflow: hidden;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.3);
        }

        .submit-btn::before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255,255,255,0.4), transparent);
            transition: left 0.5s;
        }

        .submit-btn:hover::before {
            left: 100%;
        }

        @keyframes gradientShift {
            0% { background-position: 0% 50%; }
            50% { background-position: 100% 50%; }
            100% { background-position: 0% 50%; }
        }

        .submit-btn:hover {
            transform: translateY(-8px) scale(1.08);
            box-shadow: 0 35px 80px rgba(255, 107, 107, 0.8);
        }

        .error-msg {
            margin-top: 20px;
            color: #fff;
            background: rgba(255, 80, 80, 0.5);
            border-radius: 12px;
            padding: 12px 24px;
            font-size: 1rem;
            display: none;
        }

        @media (max-width: 768px) {
            .form-row {
                flex-direction: column;
                gap: 25px;
            }
            
            .logo {
                font-size: 3.5rem;
            }
            
            .container {
                padding: 45px 30px;
            }
            
            select {
                padding: 18px 25px;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <h1 class="logo">RANKFORGE</h1>
        <p class="subtitle">Where Data Reveals Rank Trends</p>
        
        <form id="selectionForm">
            <div class="form-row">
                <div class="form-group">
                    <label for="college">🎓 Select College</label>
                    <select name="college" id="college" required>
                        <option value="">Choose a college...</option>
                        <option value="mmcoe">Marathwada Mitra Mandal College</option>
                        <option value="cummins">MKSSS Cummins</option>
                        <option value="coep">COEP</option>
                        <option value="aissms">AISSMS COE</option>
                        <option value="dyp">DYP Akurdi</option>
                        <option value="pccoe">PCCOE</option>
                        <option value="mit">MIT Aandi</option>
                        <option value="jspm">JSPM</option>
                        <option value="pict">PICT</option>
                        <option value="vit">VIT</option>
                        <option value="pvg">PVG</option>
                        <option value="iot">AISSMS IOT</option>
                    </select>
                </div>
                
                <div class="form-group">
                    <label for="year">📅 Select Year</label>
                    <select name="year" id="year" required>
                        <option value="">Choose a year...</option>
                        <option value="2022-23">2022-23</option>
                        <option value="2023-24">2023-24</option>
                        <option value="2024-25">2024-25</option>
                        <option value="2025-26">2025-26</option>
                    </select>
                </div>
            </div>
            
            <button type="submit" class="submit-btn">🚀 View Rankings Now</button>
            <div class="error-msg" id="errorMsg">No data available for this selection yet.</div>
        </form>
    </div>

    <script>
        const sheets = {
            "mmcoe-2022-23": "https://1drv.ms/x/c/410C82CCFF265D1E/IQAEHIuRnAp0TroGbsPziGkfAReBg4l0jjygtK3NfZ5ItfA?e=vAfQW3",
            "coep-2022-23": "https://public.tableau.com/views/COEP2223/Dashboard2?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link",
            "coep-2023-24": "https://public.tableau.com/views/COEP23-24/Dashboard1?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link",
            "coep-2024-25":"https://public.tableau.com/views/COEP23-24/Dashboard1?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link",
            "coep-2025-26":"https://public.tableau.com/views/COEP25-26/Dashboard1?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link",
            "pict-2022-23":"https://public.tableau.com/views/PICT22-23/Dashboard1?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link",
            "pict-2023-24" :"https://public.tableau.com/views/PICT23-24/Dashboard1?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link",
            "pict-2024-25":"https://public.tableau.com/views/PICT24-25/Dashboard1?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link",
            "pict-2025-26":"https://public.tableau.com/views/PICT25-26/Dashboard1?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link",
            "pccoe-2022-23":"https://public.tableau.com/views/PCCOER22-23/Dashboard1?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link",
            "pccoe-2023-24":"https://public.tableau.com/views/PCCOER23-34/Dashboard1?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link",
            "pccoe-2024-25":"https://public.tableau.com/views/PCCOER24-25/Dashboard1?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link",
            "pccoe-2025-26":"https://public.tableau.com/views/PCCOER25-26/Dashboard1?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link",
            "iot-2022-23":"https://public.tableau.com/views/AISSMSIOIT2022-23/Dashboard1?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link",
            "iot-2023-24":"https://public.tableau.com/views/AISSMSIOIT2023-24/Dashboard1?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link",
            "iot-2024-25":"https://public.tableau.com/views/AISSMSIOIT2024-25/Dashboard1?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link",
            "iot-2025-26":"https://public.tableau.com/views/AISSMSIOIT2025-26/Dashboard1?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link",
            "aissms-2022-23":"https://public.tableau.com/views/AISSMSCOE2022-23/Dashboard1?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link",
            "aissms-2023-24":"https://public.tableau.com/views/AISSMSCOE2023-24/Dashboard1?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link",
            "aissms-2024-25":"https://public.tableau.com/views/AISSMSCOE2024-25/Dashboard1?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link",
            "aissms-2025-26":"https://public.tableau.com/views/AISSMSCOE2025-26/Dashboard1?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link",
            "mmcoe-2022-23" : "https://public.tableau.com/views/tabmmcoe22-23/Dashboard1?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link",
            "mmcoe-2023-24":"https://public.tableau.com/views/tabmmcoe23-24/Dashboard1?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link",
            "mmcoe-2024-25":"https://public.tableau.com/views/tabmmcoe24-25/Dashboard1?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link",
            "mmcoe-2025-26":"https://public.tableau.com/views/tabmmcoe25-26/Dashboard1?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link",
            "mit-2022-23":"https://public.tableau.com/views/tabMIT22-23/Dashboard1?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link",
            "mit-2023-24":"https://public.tableau.com/views/tabMIT23-24/Dashboard2?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link",
             "mit-2024-25":"https://public.tableau.com/views/tabMIT24-25/Dashboard2?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link",
            "pvg-2022-23": "https://public.tableau.com/views/tabPVG22-23/Dashboard1?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link",
            "pvg-2023-24": "https://public.tableau.com/views/tabPVG23-24/Dashboard1?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link",
            "pvg-2024-25":"https://public.tableau.com/views/TabPVG24-25/Dashboard1?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link",
            "pvg-2025-26":"https://public.tableau.com/views/TabPVG25-26/Dashboard1?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link",
            "dyp-2022-23": "https://public.tableau.com/views/tabDYP22-23/Dashboard1?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link",
            "dyp-2023-24": "https://public.tableau.com/views/tabDYP23-24/Dashboard1?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link",
            "dyp-2024-25":"https://public.tableau.com/views/tabDYP24-25/Dashboard1?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link",
            "dyp-2025-26":"https://public.tableau.com/views/tabDYP25-26/Dashboard1?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link",
            "vit-2022-23": "https://public.tableau.com/views/tabVIT22-23/Dashboard1?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link",
            "vit-2023-24": "https://public.tableau.com/views/tabVIT23-24/Dashboard1?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link",
            "cummins-2022-23": "https://public.tableau.com/views/cummins22-23/Dashboard1?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link",
            "cummins-2023-24": "https://public.tableau.com/views/cummins23-24/Dashboard1?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link",
            "cummins-2024-25":"https://public.tableau.com/views/cummins24-25/Dashboard1?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link",
            "cummins-2025-26":"https://public.tableau.com/views/cummins25-26/Dashboard1?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link",

            

            // Add more entries below in the format:
            // "collegeid-year": "https://your-link-here",
            // "coep-2023-24": "https://...",
        };

        document.getElementById('selectionForm').addEventListener('submit', function(event) {
            event.preventDefault();

            const college = document.getElementById('college').value;
            const year = document.getElementById('year').value;
            const key = `${college}-${year}`;

            const errorMsg = document.getElementById('errorMsg');
            errorMsg.style.display = 'none';

            if (sheets[key]) {
                window.open(sheets[key], '_blank');
            } else {
                errorMsg.style.display = 'block';
                errorMsg.textContent = `No data available for this selection (${key}). Please try another combination.`;
            }
        });
    </script>
</body>
</html>
