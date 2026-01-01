<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>LORD_DO - Code Créateur</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Poppins', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
            background: #0a0a0a;
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 20px;
            position: relative;
            overflow-x: hidden;
        }

        body::before {
            content: '';
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: 
                radial-gradient(circle at 20% 50%, rgba(255, 215, 0, 0.1) 0%, transparent 50%),
                radial-gradient(circle at 80% 80%, rgba(255, 255, 255, 0.05) 0%, transparent 50%);
            pointer-events: none;
            z-index: 0;
        }

        .container {
            background: rgba(18, 18, 18, 0.95);
            backdrop-filter: blur(20px);
            border-radius: 30px;
            padding: 50px 40px;
            max-width: 500px;
            width: 100%;
            box-shadow: 
                0 0 60px rgba(255, 215, 0, 0.15),
                0 25px 70px rgba(0, 0, 0, 0.8),
                inset 0 0 0 1px rgba(255, 255, 255, 0.1);
            position: relative;
            z-index: 1;
        }

        .lightbulb {
            width: 80px;
            height: 80px;
            margin: 0 auto 30px;
            position: relative;
            animation: glow 2s ease-in-out infinite;
        }

        @keyframes glow {
            0%, 100% { filter: drop-shadow(0 0 20px rgba(255, 215, 0, 0.8)); }
            50% { filter: drop-shadow(0 0 40px rgba(255, 215, 0, 1)); }
        }

        .bulb {
            width: 50px;
            height: 65px;
            background: radial-gradient(circle at 30% 30%, #fff, #ffd700);
            border-radius: 50% 50% 50% 50% / 60% 60% 40% 40%;
            position: relative;
            margin: 0 auto;
            box-shadow: 0 0 30px rgba(255, 215, 0, 0.8);
        }

        .bulb::before {
            content: '';
            position: absolute;
            top: 100%;
            left: 50%;
            transform: translateX(-50%);
            width: 30px;
            height: 15px;
            background: linear-gradient(to bottom, #333, #1a1a1a);
            border-radius: 0 0 5px 5px;
        }

        .profile-section {
            text-align: center;
            margin-bottom: 40px;
        }

        .profile-img-container {
            width: 130px;
            height: 130px;
            margin: 0 auto 25px;
            position: relative;
        }

        .profile-img {
            width: 100%;
            height: 100%;
            border-radius: 50%;
            background: linear-gradient(135deg, #1a1a1a, #333);
            display: flex;
            align-items: center;
            justify-content: center;
            overflow: hidden;
            border: 3px solid #ffd700;
            box-shadow: 
                0 0 30px rgba(255, 215, 0, 0.5),
                inset 0 0 20px rgba(0, 0, 0, 0.5);
            position: relative;
        }

        .profile-img img, .profile-img video {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        .profile-initials {
            font-size: 42px;
            color: #ffd700;
            font-weight: 900;
            text-shadow: 0 0 20px rgba(255, 215, 0, 0.8);
        }

        h1 {
            color: #fff;
            margin-bottom: 12px;
            font-size: 32px;
            font-weight: 800;
            text-shadow: 0 0 30px rgba(255, 215, 0, 0.5);
            letter-spacing: 2px;
        }

        .subtitle {
            color: #ffd700;
            font-size: 15px;
            font-weight: 600;
            letter-spacing: 1px;
        }

        .description {
            color: #aaa;
            font-size: 14px;
            margin-top: 15px;
            line-height: 1.6;
        }

        .social-links {
            display: flex;
            flex-direction: column;
            gap: 14px;
            margin-bottom: 30px;
        }

        .social-link {
            display: flex;
            align-items: center;
            padding: 18px 24px;
            background: linear-gradient(135deg, rgba(255, 215, 0, 0.1), rgba(255, 215, 0, 0.05));
            color: #fff;
            text-decoration: none;
            border-radius: 16px;
            transition: all 0.3s ease;
            font-weight: 600;
            font-size: 16px;
            border: 2px solid rgba(255, 215, 0, 0.3);
            position: relative;
            overflow: hidden;
        }

        .social-link::before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(135deg, #ffd700, #ffed4e);
            transition: left 0.4s ease;
            z-index: 0;
        }

        .social-link:hover::before {
            left: 0;
        }

        .social-link:hover {
            transform: translateY(-3px);
            box-shadow: 0 15px 40px rgba(255, 215, 0, 0.4);
            border-color: #ffd700;
            color: #000;
        }

        .social-link svg {
            width: 26px;
            height: 26px;
            margin-right: 15px;
            position: relative;
            z-index: 1;
            transition: transform 0.3s ease;
        }

        .social-link:hover svg {
            transform: scale(1.1);
        }

        .social-link span {
            position: relative;
            z-index: 1;
        }

        .admin-toggle {
            text-align: center;
            margin-top: 25px;
            position: relative;
        }

        .menu-dots {
            background: rgba(255, 215, 0, 0.1);
            border: 1px solid rgba(255, 215, 0, 0.3);
            color: #ffd700;
            font-size: 24px;
            cursor: pointer;
            padding: 8px 16px;
            border-radius: 50%;
            transition: all 0.3s;
            font-weight: 900;
            line-height: 1;
        }

        .menu-dots:hover {
            background: rgba(255, 215, 0, 0.2);
            border-color: #ffd700;
            box-shadow: 0 0 20px rgba(255, 215, 0, 0.3);
            transform: scale(1.1);
        }

        .dropdown-menu {
            display: none;
            position: absolute;
            bottom: 100%;
            left: 50%;
            transform: translateX(-50%);
            margin-bottom: 10px;
            background: #1a1a1a;
            border: 2px solid #ffd700;
            border-radius: 12px;
            padding: 8px;
            min-width: 200px;
            box-shadow: 0 0 30px rgba(255, 215, 0, 0.5);
            z-index: 100;
        }

        .dropdown-menu.active {
            display: block;
            animation: slideUp 0.3s ease;
        }

        @keyframes slideUp {
            from {
                opacity: 0;
                transform: translateX(-50%) translateY(10px);
            }
            to {
                opacity: 1;
                transform: translateX(-50%) translateY(0);
            }
        }

        .dropdown-item {
            padding: 12px 16px;
            color: #ffd700;
            text-decoration: none;
            display: flex;
            align-items: center;
            gap: 10px;
            border-radius: 8px;
            transition: all 0.3s;
            cursor: pointer;
            font-weight: 600;
            font-size: 14px;
        }

        .dropdown-item:hover {
            background: rgba(255, 215, 0, 0.2);
        }

        .modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.9);
            z-index: 1000;
            justify-content: center;
            align-items: center;
        }

        .modal.active {
            display: flex;
        }

        .modal-content {
            background: #1a1a1a;
            padding: 40px;
            border-radius: 20px;
            max-width: 400px;
            width: 90%;
            border: 2px solid #ffd700;
            box-shadow: 0 0 50px rgba(255, 215, 0, 0.5);
        }

        .modal-content h2 {
            color: #ffd700;
            margin-bottom: 25px;
            text-align: center;
            font-size: 24px;
        }

        .modal-content input {
            width: 100%;
            padding: 15px;
            background: rgba(255, 255, 255, 0.05);
            border: 2px solid rgba(255, 215, 0, 0.3);
            border-radius: 12px;
            color: #fff;
            font-size: 16px;
            margin-bottom: 20px;
            transition: all 0.3s;
        }

        .modal-content input:focus {
            outline: none;
            border-color: #ffd700;
            box-shadow: 0 0 20px rgba(255, 215, 0, 0.3);
        }

        .modal-buttons {
            display: flex;
            gap: 10px;
        }

        .modal-buttons button {
            flex: 1;
            padding: 14px;
            border: none;
            border-radius: 12px;
            font-weight: 700;
            cursor: pointer;
            transition: all 0.3s;
            font-size: 15px;
        }

        .btn-primary {
            background: linear-gradient(135deg, #ffd700, #ffed4e);
            color: #000;
        }

        .btn-primary:hover {
            transform: translateY(-2px);
            box-shadow: 0 8px 25px rgba(255, 215, 0, 0.5);
        }

        .btn-secondary {
            background: rgba(255, 255, 255, 0.1);
            color: #fff;
            border: 1px solid rgba(255, 255, 255, 0.2);
        }

        .btn-secondary:hover {
            background: rgba(255, 255, 255, 0.15);
        }

        .admin-panel {
            display: none;
            margin-top: 30px;
            padding-top: 30px;
            border-top: 2px solid rgba(255, 215, 0, 0.2);
        }

        .admin-panel.active {
            display: block;
        }

        .admin-panel h3 {
            color: #ffd700;
            margin-bottom: 20px;
            font-size: 20px;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .admin-section {
            background: rgba(255, 215, 0, 0.05);
            padding: 20px;
            border-radius: 16px;
            margin-bottom: 20px;
            border: 1px solid rgba(255, 215, 0, 0.2);
        }

        .admin-section h4 {
            color: #ffd700;
            margin-bottom: 15px;
            font-size: 16px;
        }

        .edit-form {
            display: flex;
            flex-direction: column;
            gap: 12px;
        }

        .edit-form input, .edit-form select, .edit-form textarea {
            padding: 14px;
            background: rgba(0, 0, 0, 0.5);
            border: 2px solid rgba(255, 215, 0, 0.3);
            border-radius: 10px;
            color: #fff;
            font-size: 14px;
            transition: all 0.3s;
            font-family: inherit;
        }

        .edit-form textarea {
            resize: vertical;
            min-height: 80px;
        }

        .edit-form input:focus, .edit-form select:focus, .edit-form textarea:focus {
            outline: none;
            border-color: #ffd700;
            box-shadow: 0 0 15px rgba(255, 215, 0, 0.2);
        }

        .edit-form button {
            padding: 14px;
            background: linear-gradient(135deg, #ffd700, #ffed4e);
            color: #000;
            border: none;
            border-radius: 10px;
            cursor: pointer;
            font-weight: 700;
            font-size: 15px;
            transition: all 0.3s;
        }

        .edit-form button:hover {
            transform: translateY(-2px);
            box-shadow: 0 8px 20px rgba(255, 215, 0, 0.4);
        }

        .network-list {
            display: flex;
            flex-direction: column;
            gap: 10px;
            max-height: 300px;
            overflow-y: auto;
        }

        .network-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 12px 15px;
            background: rgba(0, 0, 0, 0.4);
            border-radius: 10px;
            border: 1px solid rgba(255, 215, 0, 0.2);
        }

        .network-item span {
            color: #fff;
            font-size: 14px;
        }

        .delete-btn {
            background: #ff4444;
            color: white;
            border: none;
            padding: 6px 14px;
            border-radius: 8px;
            cursor: pointer;
            font-size: 13px;
            font-weight: 600;
            transition: all 0.3s;
        }

        .delete-btn:hover {
            background: #ff0000;
            box-shadow: 0 4px 15px rgba(255, 68, 68, 0.4);
        }

        .file-input-wrapper {
            position: relative;
            overflow: hidden;
            display: inline-block;
            width: 100%;
        }

        .file-input-wrapper input[type=file] {
            position: absolute;
            left: -9999px;
        }

        .file-input-label {
            display: block;
            padding: 14px;
            background: rgba(255, 215, 0, 0.1);
            color: #ffd700;
            text-align: center;
            border-radius: 10px;
            cursor: pointer;
            border: 2px dashed rgba(255, 215, 0, 0.3);
            transition: all 0.3s;
            font-weight: 600;
        }

        .file-input-label:hover {
            background: rgba(255, 215, 0, 0.2);
            border-color: #ffd700;
        }

        .logout-btn {
            margin-top: 20px;
            width: 100%;
            padding: 12px;
            background: rgba(255, 68, 68, 0.2);
            color: #ff4444;
            border: 1px solid rgba(255, 68, 68, 0.3);
            border-radius: 10px;
            cursor: pointer;
            font-weight: 600;
            transition: all 0.3s;
        }

        .logout-btn:hover {
            background: rgba(255, 68, 68, 0.3);
            border-color: #ff4444;
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="lightbulb">
            <div class="bulb"></div>
        </div>

        <div class="profile-section">
            <div class="profile-img-container">
                <div class="profile-img" id="profileImgDiv">
                    <div class="profile-initials">LD</div>
                </div>
            </div>
            <h1 id="profileName">LORD_DO</h1>
            <p class="subtitle">Code Créateur • LORD_DO</p>
            <p class="description" id="profileDescription">Créateur de contenu passionné</p>
        </div>
        
        <div class="social-links" id="socialLinks"></div>

        <div class="admin-toggle">
            <button class="menu-dots" onclick="toggleMenu()">⋮</button>
            <div class="dropdown-menu" id="dropdownMenu">
                <div class="dropdown-item" onclick="showPasswordModal(); toggleMenu();">
                    🔒 Mode Administrateur
                </div>
            </div>
        </div>

        <div class="admin-panel" id="adminPanel">
            <h3>⚙️ Panneau d'Administration</h3>
            
            <div class="admin-section">
                <h4>🖼️ Photo/Vidéo de profil</h4>
                <div class="edit-form">
                    <select id="mediaType" onchange="toggleMediaInput()">
                        <option value="image">📷 Photo</option>
                        <option value="video">🎥 Vidéo</option>
                        <option value="url">🔗 URL (Photo/Vidéo)</option>
                    </select>
                    <div class="file-input-wrapper" id="fileUploadDiv">
                        <input type="file" id="profileMediaInput" accept="image/*,video/*" onchange="updateProfileMedia(event)">
                        <label for="profileMediaInput" class="file-input-label">📁 Choisir un fichier</label>
                    </div>
                    <input type="url" id="mediaUrlInput" placeholder="URL de l'image ou vidéo" style="display:none;">
                    <button onclick="updateProfileFromUrl()" id="urlSubmitBtn" style="display:none;">💾 Appliquer l'URL</button>
                </div>
            </div>

            <div class="admin-section">
                <h4>✏️ Profil</h4>
                <div class="edit-form">
                    <input type="text" id="editName" placeholder="Nom du profil">
                    <textarea id="editDescription" placeholder="Description"></textarea>
                    <button onclick="updateProfile()">💾 Enregistrer</button>
                </div>
            </div>

            <div class="admin-section">
                <h4>➕ Ajouter un réseau</h4>
                <div class="edit-form">
                    <select id="networkType">
                        <option value="">Choisir un réseau</option>
                        <option value="tiktok">TikTok</option>
                        <option value="instagram">Instagram</option>
                        <option value="youtube">YouTube</option>
                        <option value="twitter">Twitter/X</option>
                        <option value="twitch">Twitch</option>
                        <option value="discord">Discord</option>
                        <option value="snapchat">Snapchat</option>
                        <option value="facebook">Facebook</option>
                        <option value="autre">Autre</option>
                    </select>
                    <input type="text" id="customName" placeholder="Nom personnalisé (si 'Autre')" style="display:none;">
                    <input type="url" id="networkUrl" placeholder="URL complète du profil">
                    <button onclick="addNetwork()">➕ Ajouter</button>
                </div>
            </div>

            <div class="admin-section">
                <h4>📋 Gérer les réseaux</h4>
                <div class="network-list" id="networkList"></div>
            </div>

            <button class="logout-btn" onclick="logout()">🚪 Déconnexion</button>
        </div>
    </div>

    <div class="modal" id="passwordModal">
        <div class="modal-content">
            <h2>🔐 Authentification</h2>
            <input type="password" id="passwordInput" placeholder="Entrez le mot de passe" onkeypress="if(event.key==='Enter') checkPassword()">
            <div class="modal-buttons">
                <button class="btn-secondary" onclick="closePasswordModal()">Annuler</button>
                <button class="btn-primary" onclick="checkPassword()">Connexion</button>
            </div>
        </div>
    </div>

    <script>
        const PASSWORD = '210922';
        let isAuthenticated = false;

        let profileData = {
            name: 'LORD_DO',
            description: 'Créateur de contenu passionné',
            mediaUrl: null,
            mediaType: 'initials'
        };

        let networks = [
            { name: 'TikTok', url: 'https://www.tiktok.com/@ragged_fury?_r=1&_t=ZG-92fv9OflDjl', type: 'tiktok' },
            { name: 'Discord', url: 'https://discord.gg/pSb6daSjJ', type: 'discord' },
            { name: 'Twitter/X', url: 'https://x.com/ragged_fury', type: 'twitter' },
            { name: 'Twitch', url: 'https://www.twitch.tv/twitch_lorrd_do?sr=a', type: 'twitch' },
            { name: 'Instagram', url: 'https://www.instagram.com/lorrd_do?igsh=bHBpa2s1ODhoaTNo', type: 'instagram' },
            { name: 'YouTube', url: 'https://youtube.com/@youtube_lord_do?si=gZ94vZ-s8QbGEfLQ', type: 'youtube' }
        ];

        const icons = {
            tiktok: '<svg fill="currentColor" viewBox="0 0 24 24"><path d="M19.59 6.69a4.83 4.83 0 0 1-3.77-4.25V2h-3.45v13.67a2.89 2.89 0 0 1-5.2 1.74 2.89 2.89 0 0 1 2.31-4.64 2.93 2.93 0 0 1 .88.13V9.4a6.84 6.84 0 0 0-1-.05A6.33 6.33 0 0 0 5 20.1a6.34 6.34 0 0 0 10.86-4.43v-7a8.16 8.16 0 0 0 4.77 1.52v-3.4a4.85 4.85 0 0 1-1-.1z"/></svg>',
            instagram: '<svg fill="currentColor" viewBox="0 0 24 24"><path d="M12 2.163c3.204 0 3.584.012 4.85.07 3.252.148 4.771 1.691 4.919 4.919.058 1.265.069 1.645.069 4.849 0 3.205-.012 3.584-.069 4.849-.149 3.225-1.664 4.771-4.919 4.919-1.266.058-1.644.07-4.85.07-3.204 0-3.584-.012-4.849-.07-3.26-.149-4.771-1.699-4.919-4.92-.058-1.265-.07-1.644-.07-4.849 0-3.204.013-3.583.07-4.849.149-3.227 1.664-4.771 4.919-4.919 1.266-.057 1.645-.069 4.849-.069zm0-2.163c-3.259 0-3.667.014-4.947.072-4.358.2-6.78 2.618-6.98 6.98-.059 1.281-.073 1.689-.073 4.948 0 3.259.014 3.668.072 4.948.2 4.358 2.618 6.78 6.98 6.98 1.281.058 1.689.072 4.948.072 3.259 0 3.668-.014 4.948-.072 4.354-.2 6.782-2.618 6.979-6.98.059-1.28.073-1.689.073-4.948 0-3.259-.014-3.667-.072-4.947-.196-4.354-2.617-6.78-6.979-6.98-1.281-.059-1.69-.073-4.949-.073zm0 5.838c-3.403 0-6.162 2.759-6.162 6.162s2.759 6.163 6.162 6.163 6.162-2.759 6.162-6.163c0-3.403-2.759-6.162-6.162-6.162zm0 10.162c-2.209 0-4-1.79-4-4 0-2.209 1.791-4 4-4s4 1.791 4 4c0 2.21-1.791 4-4 4zm6.406-11.845c-.796 0-1.441.645-1.441 1.44s.645 1.44 1.441 1.44c.795 0 1.439-.645 1.439-1.44s-.644-1.44-1.439-1.44z"/></svg>',
            youtube: '<svg fill="currentColor" viewBox="0 0 24 24"><path d="M23.498 6.186a3.016 3.016 0 0 0-2.122-2.136C19.505 3.545 12 3.545 12 3.545s-7.505 0-9.377.505A3.017 3.017 0 0 0 .502 6.186C0 8.07 0 12 0 12s0 3.93.502 5.814a3.016 3.016 0 0 0 2.122 2.136c1.871.505 9.376.505 9.376.505s7.505 0 9.377-.505a3.015 3.015 0 0 0 2.122-2.136C24 15.93 24 12 24 12s0-3.93-.502-5.814zM9.545 15.568V8.432L15.818 12l-6.273 3.568z"/></svg>',
            twitter: '<svg fill="currentColor" viewBox="0 0 24 24"><path d="M18.244 2.25h3.308l-7.227 8.26 8.502 11.24H16.17l-5.214-6.817L4.99 21.75H1.68l7.73-8.835L1.254 2.25H8.08l4.713 6.231zm-1.161 17.52h1.833L7.084 4.126H5.117z"/></svg>',
            twitch: '<svg fill="currentColor" viewBox="0 0 24 24"><path d="M11.571 4.714h1.715v5.143H11.57zm4.715 0H18v5.143h-1.714zM6 0L1.714 4.286v15.428h5.143V24l4.286-4.286h3.428L22.286 12V0zm14.571 11.143l-3.428 3.428h-3.429l-3 3v-3H6.857V1.714h13.714Z"/></svg>',
            discord: '<svg fill="currentColor" viewBox="0 0 24 24"><path d="M20.317 4.37a19.791 19.791 0 0 0-4.885-1.515.074.074 0 0 0-.079.037c-.21.375-.444.864-.608 1.25a18.27 18.27 0 0 0-5.487 0 12.64 12.64 0 0 0-.617-1.25.077.077 0 0 0-.079-.037A19.736 19.736 0 0 0 3.677 4.37a.07.07 0 0 0-.032.027C.533 9.046-.32 13.58.099 18.057a.082.082 0 0 0 .031.057 19.9 19.9 0 0 0 5.993 3.03.078.078 0 0 0 .084-.028c.462-.63.874-1.295 1.226-1.994a.076.076 0 0 0-.041-.106 13.107 13.107 0 0 1-1.872-.892.077.077 0 0 1-.008-.128 10.2 10.2 0 0 0 .372-.292.074.074 0 0 1 .077-.01c3.928 1.793 8.18 1.793 12.062 0a.074.074 0 0 1 .078.01c.12.098.246.198.373.292a.077.077 0 0 1-.006.127 12.299 12.299 0 0 1-1.873.892.077.077 0 0 0-.041.107c.36.698.772 1.362 1.225 1.993a.076.076 0 0 0 .084.028 19.839 19.839 0 0 0 6.002-3.03.077.077 0 0 0 .032-.054c.5-5.177-.838-9.674-3.549-13.66a.061.061 0 0 0-.031-.03zM8.02 15.33c-1.183 0-2.157-1.085-2.157-2.419 0-1.333.956-2.419 2.157-2.419 1.21 0 2.176 1.096 2.157 2.42 0 1.333-.956 2.418-2.157 2.418zm7.975 0c-1.183 0-2.157-1.085-2.157-2.419 0-1.333.955-2.419 2.157-2.419 1.21 0 2.176 1.096 2.157 2.42 0 1.333-.946 2.418-2.157 2.418z"/></svg>',
            snapchat: '<svg fill="currentColor" viewBox="0 0 24 24"><path d="M12 0C8.74 0 7.14.99 6.35 3.12c-.37.99-.32 2.32-.24 3.3.09.99.07 1.92-.37 2.22-.44.3-1.1.15-1.66-.07-.18-.07-.37-.08-.5-.08-.36 0-.64.18-.76.5-.11.32.03.66.45.87.84.42 1.17.81 1.17 1.11 0 .3-.33.69-1.17 1.11-.42.21-.56.55-.45.87.12.32.4.5.76.5.13 0 .32-.01.5-.08.56-.22 1.22-.37 1.66-.07.44.3.46 1.23.37 2.22-.08.98-.13 2.31.24 3.3C7.14 23.01 8.74 24 12 24s4.86-.99 5.65-3.12c.37-.99.32-2.32.24-3.3-.09-.99-.07-1.92.37-2.22.44-.3 1.1-.15 1.66.07.18.07.37.08.5.08.36 0 .64-.18.76-.5.11-.32-.03-.66-.45-.87-.84-.42-1.17-.81-1.17-1.11 0-.3.33-.69 1.17-1.11.42-.21.56-.55.45-.87-.12-.32-.4-.5-.76-.5-.13 0-.32.01-.5.08-.56.22-1.22.37-1.66.07-.44-.3-.46-1.23-.37-2.22.08-.98.13-2.31-.24-3.3C16.86.99 15.26 0 12 0z"/></svg>',
            facebook: '<svg fill="currentColor" viewBox="0 0 24 24"><path d="M24 12.073c0-6.627-5.373-12-12-12s-12 5.373-12 12c0 5.99 4.388 10.954 10.125 11.854v-8.385H7.078v-3.47h3.047V9.43c0-3.007 1.792-4.669 4.533-4.669 1.312 0 2.686.235 2.686.235v2.953H15.83c-1.491 0-1.956.925-1.956 1.874v2.25h3.328l-.532 3.47h-2.796v8.385C19.612 23.027 24 18.062 24 12.073z"/></svg>',
            autre: '<svg fill="currentColor" viewBox="0 0 24 24"><path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm0 18c-4.41 0-8-3.59-8-8s3.59-8 8-8 8 3.59 8 8-3.59 8-8 8zm-1-13h2v6h-2zm0 8h2v2h-2z"/></svg>'
        };

        function renderLinks() {
            const container = document.getElementById('socialLinks');
            container.innerHTML = networks.map(network => `
                <a href="${network.url}" target="_blank" class="social-link">
                    ${icons[network.type] || icons.autre}
                    <span>${network.name}</span>
                </a>
            `).join('');
        }

        function renderAdminList() {
            const list = document.getElementById('networkList');
            if (networks.length === 0) {
                list.innerHTML = '<p style="color: #888; text-align: center; padding: 20px;">Aucun réseau ajouté</p>';
                return;
            }
            list.innerHTML = networks.map((network, index) => `
                <div class="network-item">
                    <span>${network.name}</span>
                    <button class="delete-btn" onclick="deleteNetwork(${index})">🗑️</button>
                </div>
            `).join('');
        }

        function showPasswordModal() {
            if (isAuthenticated) {
                document.getElementById('adminPanel').classList.add('active');
                renderAdminList();
                document.getElementById('editName').value = profileData.name;
                document.getElementById('editDescription').value = profileData.description;
            } else {
                document.getElementById('passwordModal').classList.add('active');
                document.getElementById('passwordInput').value = '';
                setTimeout(() => document.getElementById('passwordInput').focus(), 100);
            }
        }

        function toggleMenu() {
            document.getElementById('dropdownMenu').classList.toggle('active');
        }

        function closePasswordModal() {
            document.getElementById('passwordModal').classList.remove('active');
        }

        function checkPassword() {
            const input = document.getElementById('passwordInput').value;
            if (input === PASSWORD) {
                isAuthenticated = true;
                closePasswordModal();
                document.getElementById('adminPanel').classList.add('active');
                renderAdminList();
                document.getElementById('editName').value = profileData.name;
                document.getElementById('editDescription').value = profileData.description;
            } else {
                alert('❌ Mot de passe incorrect !');
                document.getElementById('passwordInput').value = '';
                document.getElementById('passwordInput').focus();
            }
        }

        function logout() {
            if (confirm('Voulez-vous vraiment fermer le panneau admin ?')) {
                document.getElementById('adminPanel').classList.remove('active');
            }
        }

        function toggleMediaInput() {
            const mediaType = document.getElementById('mediaType').value;
            const fileDiv = document.getElementById('fileUploadDiv');
            const urlInput = document.getElementById('mediaUrlInput');
            const urlBtn = document.getElementById('urlSubmitBtn');
            const fileInput = document.getElementById('profileMediaInput');

            if (mediaType === 'url') {
                fileDiv.style.display = 'none';
                urlInput.style.display = 'block';
                urlBtn.style.display = 'block';
            } else {
                fileDiv.style.display = 'block';
                urlInput.style.display = 'none';
                urlBtn.style.display = 'none';
                fileInput.accept = mediaType === 'image' ? 'image/*' : 'video/*';
            }
        }

        function addNetwork() {
            const type = document.getElementById('networkType').value;
            const url = document.getElementById('networkUrl').value;
            const customName = document.getElementById('customName').value;

            if (!type || !url) {
                alert('⚠️ Veuillez remplir tous les champs');
                return;
            }

            const networkNames = {
                tiktok: 'TikTok', instagram: 'Instagram', youtube: 'YouTube',
                twitter: 'Twitter/X', facebook: 'Facebook', twitch: 'Twitch',
                discord: 'Discord', snapchat: 'Snapchat',
                autre: customName || 'Autre réseau'
            };

            networks.push({ name: networkNames[type], url: url, type: type });
            document.getElementById('networkType').value = '';
            document.getElementById('networkUrl').value = '';
            document.getElementById('customName').value = '';
            document.getElementById('customName').style.display = 'none';
            renderLinks();
            renderAdminList();
            alert('✅ Réseau ajouté !');
        }

        function deleteNetwork(index) {
            if (confirm('🗑️ Supprimer ce réseau ?')) {
                networks.splice(index, 1);
                renderLinks();
                renderAdminList();
            }
        }

        function updateProfile() {
            const name = document.getElementById('editName').value;
            const description = document.getElementById('editDescription').value;
            if (!name) {
                alert('⚠️ Le nom ne peut pas être vide');
                return;
            }
            profileData.name = name;
            profileData.description = description;
            document.getElementById('profileName').textContent = name;
            document.getElementById('profileDescription').textContent = description;
            alert('✅ Profil mis à jour !');
        }

        function updateProfileMedia(event) {
            const file = event.target.files[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = function(e) {
                const imgDiv = document.getElementById('profileImgDiv');
                if (file.type.startsWith('image/')) {
                    imgDiv.innerHTML = '<img src="' + e.target.result + '" alt="Profile">';
                    alert('✅ Photo mise à jour !');
                } else if (file.type.startsWith('video/')) {
                    imgDiv.innerHTML = '<video src="' + e.target.result + '" autoplay loop muted playsinline></video>';
                    alert('✅ Vidéo mise à jour !');
                }
            };
            reader.readAsDataURL(file);
        }

        function updateProfileFromUrl() {
            const url = document.getElementById('mediaUrlInput').value;
            if (!url) {
                alert('⚠️ Veuillez entrer une URL');
                return;
            }
            const imgDiv = document.getElementById('profileImgDiv');
            const isVideo = url.includes('.mp4') || url.includes('.webm') || url.includes('video');
            if (isVideo) {
                imgDiv.innerHTML = '<video src="' + url + '" autoplay loop muted playsinline></video>';
            } else {
                imgDiv.innerHTML = '<img src="' + url + '" alt="Profile">';
            }
            document.getElementById('mediaUrlInput').value = '';
            alert('✅ Média mis à jour !');
        }

        document.getElementById('networkType').addEventListener('change', function() {
            document.getElementById('customName').style.display = this.value === 'autre' ? 'block' : 'none';
        });

        document.addEventListener('click', function(e) {
            const menu = document.getElementById('dropdownMenu');
            const button = document.querySelector('.menu-dots');
            if (!menu.contains(e.target) && e.target !== button) {
                menu.classList.remove('active');
            }
        });

        document.getElementById('passwordModal').addEventListener('click', function(e) {
            if (e.target === this) closePasswordModal();
        });

        renderLinks();
    </script>
</body>
</html>
