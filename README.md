[correction_en_t_te_html.html](https://github.com/user-attachments/files/36112659/correction_en_t_te_html.html)
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Yathirai Sabarimala — Gestion des Participants &amp; Comptes</title>
  <style>
    /* ==========================================================================
       STYLES NATIFS AUTONOMES — THÈME SABARIMALA (NOIR CHARBON & SAFRAN/OR)
       ========================================================================== */
    :root {
      --bg-page: #f8f7f4;
      --bg-card: #ffffff;
      --bg-muted: #f3f1ec;
      --bg-header: #18181b;
      --text-main: #18181b;
      --text-muted: #57534e;
      --text-light: #a8a29e;
      --border-color: #e7e5e4;
      --saffron: #d97706;
      --saffron-hover: #b45309;
      --saffron-light: #fef3c7;
      --saffron-border: #fcd34d;
      --green-bg: #dcfce7;
      --green-text: #166534;
      --green-border: #86efac;
      --orange-bg: #ffedd5;
      --orange-text: #9a3412;
      --orange-border: #fdba74;
      --red-bg: #fee2e2;
      --red-text: #991b1b;
      --red-border: #fca5a5;
      --blue-bg: #e0f2fe;
      --blue-text: #075985;
      --blue-border: #7dd3fc;
      --radius: 12px;
      --shadow-sm: 0 1px 3px rgba(0, 0, 0, 0.06);
      --shadow-md: 0 4px 12px rgba(0, 0, 0, 0.08);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
      background-color: var(--bg-page);
      color: var(--text-main);
      line-height: 1.5;
      min-height: 100vh;
      display: flex;
      flex-direction: column;
    }

    /* En-tête */
    .app-header {
      background-color: var(--bg-header);
      color: #ffffff;
      border-bottom: 4px solid var(--saffron);
      padding: 16px 20px;
      position: sticky;
      top: 0;
      z-index: 40;
      box-shadow: var(--shadow-md);
    }

    .header-inner {
      max-width: 1320px;
      margin: 0 auto;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 12px;
    }

    .brand-icon {
      width: 44px;
      height: 44px;
      border-radius: 12px;
      background: linear-gradient(135deg, #f59e0b, #b45309);
      color: #18181b;
      font-weight: 800;
      font-size: 22px;
      display: flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
    }

    .brand-title {
      font-size: 1.15rem;
      font-weight: 700;
      letter-spacing: -0.01em;
    }

    .brand-sub {
      font-size: 0.8rem;
      color: #d6d3d1;
    }

    .badge-mantra {
      display: inline-block;
      font-size: 0.72rem;
      font-weight: 600;
      padding: 2px 10px;
      border-radius: 999px;
      background-color: rgba(245, 158, 11, 0.2);
      color: #fde68a;
      border: 1px solid rgba(245, 158, 11, 0.4);
      margin-left: 8px;
      vertical-align: middle;
    }

    .save-status {
      font-size: 0.78rem;
      color: #86efac;
      display: flex;
      align-items: center;
      gap: 6px;
      background: rgba(255, 255, 255, 0.08);
      padding: 6px 12px;
      border-radius: 999px;
    }

    .save-dot {
      width: 8px;
      height: 8px;
      border-radius: 50%;
      background-color: #22c55e;
    }

    /* Navigation supérieure façon site web */
    .site-nav {
      background-color: #27272a;
      border-bottom: 1px solid #3f3f46;
      padding: 0 20px;
    }

    .site-nav-inner {
      max-width: 1320px;
      margin: 0 auto;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
    }

    .site-nav-links {
      display: flex;
      flex-wrap: wrap;
      gap: 4px;
    }

    .site-nav-btn {
      background: transparent;
      border: none;
      color: #d6d3d1;
      font-size: 0.88rem;
      font-weight: 600;
      padding: 12px 14px;
      cursor: pointer;
      border-bottom: 3px solid transparent;
      transition: color 0.15s, border-color 0.15s;
      font-family: inherit;
    }

    .site-nav-btn:hover {
      color: #ffffff;
    }

    .site-nav-btn.active {
      color: #fbbf24;
      border-bottom-color: #f59e0b;
    }

    /* Bandeau d'accueil / présentation du site */
    .site-hero {
      background: linear-gradient(135deg, #fffbeb 0%, #ffffff 65%, #fef3c7 100%);
      border: 1px solid var(--saffron-border);
      border-radius: 16px;
      padding: 20px 24px;
      margin-bottom: 20px;
      box-shadow: var(--shadow-sm);
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 16px;
    }

    .site-hero h1 {
      font-size: 1.35rem;
      font-weight: 800;
      color: var(--text-main);
      margin-bottom: 4px;
    }

    .site-hero p {
      font-size: 0.88rem;
      color: var(--text-muted);
      max-width: 720px;
    }

    .site-footer {
      background-color: var(--bg-header);
      color: #a8a29e;
      border-top: 3px solid var(--saffron);
      padding: 16px 20px;
      margin-top: 32px;
      font-size: 0.82rem;
    }

    .site-footer-inner {
      max-width: 1320px;
      margin: 0 auto;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
    }

    /* Conteneur principal */
    .container {
      max-width: 1320px;
      width: 100%;
      margin: 0 auto;
      padding: 20px;
      flex: 1;
    }

    /* 4 Compteurs */
    .stats-grid {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 14px;
      margin-bottom: 20px;
    }

    @media (max-width: 840px) {
      .stats-grid {
        grid-template-columns: repeat(2, 1fr);
      }
    }

    @media (max-width: 460px) {
      .stats-grid {
        grid-template-columns: 1fr;
      }
    }

    .stat-card {
      background: var(--bg-card);
      border: 1px solid var(--border-color);
      border-radius: var(--radius);
      padding: 16px;
      box-shadow: var(--shadow-sm);
      display: flex;
      flex-direction: column;
      justify-content: space-between;
    }

    .stat-card.green { border-color: var(--green-border); }
    .stat-card.orange { border-color: var(--orange-border); }
    .stat-card.blue { border-color: var(--blue-border); }

    .stat-label {
      font-size: 0.75rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.04em;
      color: var(--text-muted);
    }

    .stat-card.green .stat-label { color: var(--green-text); }
    .stat-card.orange .stat-label { color: var(--orange-text); }
    .stat-card.blue .stat-label { color: var(--blue-text); }

    .stat-value-row {
      display: flex;
      align-items: baseline;
      justify-content: space-between;
      margin-top: 8px;
    }

    .stat-value {
      font-size: 1.85rem;
      font-weight: 800;
      color: var(--text-main);
    }

    .stat-card.green .stat-value { color: var(--green-text); }
    .stat-card.orange .stat-value { color: var(--orange-text); }
    .stat-card.blue .stat-value { color: var(--blue-text); }

    .stat-hint {
      font-size: 0.75rem;
      color: var(--text-muted);
    }

    /* Onglets de navigation */
    .tabs-bar {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin-bottom: 18px;
      border-bottom: 2px solid var(--border-color);
      padding-bottom: 10px;
      align-items: center;
    }

    .tab-btn {
      padding: 10px 18px;
      border-radius: 10px;
      border: 1px solid var(--border-color);
      background: var(--bg-card);
      color: var(--text-main);
      font-size: 0.9rem;
      font-weight: 600;
      cursor: pointer;
      transition: all 0.15s ease;
    }

    .tab-btn-add-van {
      padding: 9px 14px;
      border-radius: 10px;
      border: 1px dashed var(--saffron);
      background: var(--saffron-light);
      color: #92400e;
      font-size: 0.85rem;
      font-weight: 700;
      cursor: pointer;
      transition: all 0.15s ease;
    }

    .tab-btn-add-van:hover {
      background: #fde68a;
    }

    .tab-btn:hover {
      background: var(--bg-muted);
    }

    .tab-btn.active {
      background: var(--bg-header);
      color: #ffffff;
      border-color: var(--bg-header);
      box-shadow: var(--shadow-sm);
    }

    .tab-panel {
      display: none;
    }

    .tab-panel.active {
      display: block;
    }

    /* Barre d'outils Participants */
    .toolbar {
      background: var(--bg-card);
      border: 1px solid var(--border-color);
      border-radius: var(--radius);
      padding: 16px;
      margin-bottom: 16px;
      box-shadow: var(--shadow-sm);
      display: flex;
      flex-direction: column;
      gap: 12px;
    }

    .toolbar-row {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      align-items: center;
      justify-content: space-between;
    }

    .search-box {
      flex: 1;
      min-width: 240px;
      position: relative;
    }

    .input-control, .select-control {
      width: 100%;
      padding: 9px 12px;
      border-radius: 10px;
      border: 1px solid #d6d3d1;
      background-color: #ffffff;
      color: var(--text-main);
      font-size: 0.88rem;
      font-family: inherit;
      transition: border-color 0.15s, box-shadow 0.15s;
    }

    .input-control:focus, .select-control:focus {
      outline: none;
      border-color: var(--saffron);
      box-shadow: 0 0 0 3px rgba(217, 119, 6, 0.18);
    }

    .btn-group {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      align-items: center;
    }

    .btn {
      padding: 9px 14px;
      border-radius: 10px;
      border: 1px solid transparent;
      font-size: 0.84rem;
      font-weight: 600;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      gap: 6px;
      transition: background-color 0.15s, transform 0.05s;
      font-family: inherit;
      white-space: nowrap;
    }

    .btn:active {
      transform: translateY(1px);
    }

    .btn-primary {
      background-color: var(--bg-header);
      color: #ffffff;
    }
    .btn-primary:hover {
      background-color: #27272a;
    }

    .btn-saffron {
      background-color: var(--saffron);
      color: #ffffff;
    }
    .btn-saffron:hover {
      background-color: var(--saffron-hover);
    }

    .btn-green {
      background-color: #16a34a;
      color: #ffffff;
    }
    .btn-green:hover {
      background-color: #15803d;
    }

    .btn-outline {
      background-color: #ffffff;
      border-color: #d6d3d1;
      color: var(--text-main);
    }
    .btn-outline:hover {
      background-color: var(--bg-muted);
    }

    .btn-danger-outline {
      background-color: #ffffff;
      border-color: var(--red-border);
      color: var(--red-text);
    }
    .btn-danger-outline:hover {
      background-color: var(--red-bg);
    }

    .btn-danger {
      background-color: #dc2626;
      color: #ffffff;
    }

    /* Menu déroulant du bouton "+ Ajouter" */
    .add-menu-wrap {
      position: relative;
      display: inline-block;
    }

    .add-menu-dropdown {
      display: none;
      position: absolute;
      top: calc(100% + 6px);
      left: 0;
      min-width: 195px;
      background: var(--bg-card);
      border: 1px solid var(--border-color);
      border-radius: 12px;
      box-shadow: var(--shadow-md);
      padding: 6px;
      z-index: 60;
    }

    .add-menu-dropdown.open {
      display: flex;
      flex-direction: column;
      gap: 4px;
      animation: fadeIn 0.14s ease;
    }

    .add-menu-item {
      width: 100%;
      padding: 9px 12px;
      border: none;
      border-radius: 8px;
      background: transparent;
      color: var(--text-main);
      font-size: 0.86rem;
      font-weight: 600;
      text-align: left;
      cursor: pointer;
      display: flex;
      align-items: center;
      gap: 8px;
      font-family: inherit;
      transition: background-color 0.14s ease;
    }

    .add-menu-item:hover {
      background: var(--saffron-light);
      color: #92400e;
    }

    /* Pilules de filtre statut */
    .filter-pills {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
      align-items: center;
    }

    .pill-btn {
      padding: 6px 12px;
      border-radius: 999px;
      border: 1px solid var(--border-color);
      background: var(--bg-muted);
      color: var(--text-muted);
      font-size: 0.8rem;
      font-weight: 600;
      cursor: pointer;
    }

    .pill-btn.active {
      background: var(--saffron);
      color: #ffffff;
      border-color: var(--saffron);
    }

    .account-filter-wrap {
      display: flex;
      align-items: center;
      gap: 8px;
      min-width: 240px;
    }

    .account-filter-wrap label {
      font-size: 0.82rem;
      font-weight: 600;
      color: var(--text-muted);
      white-space: nowrap;
    }

    /* Barre de confirmation inline (remplace confirm()) */
    .confirm-banner {
      display: none;
      background-color: var(--red-bg);
      border: 1px solid var(--red-border);
      border-radius: 10px;
      padding: 12px 14px;
      align-items: center;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 10px;
    }

    .confirm-banner.visible {
      display: flex;
    }

    .confirm-banner p {
      font-size: 0.85rem;
      font-weight: 600;
      color: var(--red-text);
    }

    /* Tableau éditable en direct */
    .table-card {
      background: var(--bg-card);
      border: 1px solid var(--border-color);
      border-radius: var(--radius);
      box-shadow: var(--shadow-sm);
      overflow: hidden;
    }

    .table-responsive {
      width: 100%;
      overflow-x: auto;
    }

    table {
      width: 100%;
      border-collapse: collapse;
      min-width: 820px;
    }

    thead th {
      background-color: var(--bg-muted);
      color: var(--text-muted);
      font-size: 0.75rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.04em;
      text-align: left;
      padding: 12px 10px;
      border-bottom: 1px solid var(--border-color);
    }

    tbody tr {
      border-bottom: 1px solid var(--border-color);
      transition: background-color 0.1s;
    }

    tbody tr:hover {
      background-color: #fffbeb;
    }

    tbody td {
      padding: 8px 10px;
      vertical-align: middle;
    }

    .cell-num {
      width: 56px;
      font-weight: 700;
      color: var(--text-muted);
      text-align: center;
    }

    /* Champs éditables directement dans les cellules */
    .inline-input, .inline-select {
      width: 100%;
      padding: 7px 10px;
      border-radius: 8px;
      border: 1px solid #e7e5e4;
      background-color: #fafaf9;
      color: var(--text-main);
      font-size: 0.86rem;
      font-family: inherit;
      transition: all 0.15s;
    }

    .inline-input:hover, .inline-select:hover {
      border-color: #a8a29e;
      background-color: #ffffff;
    }

    .inline-input:focus, .inline-select:focus {
      outline: none;
      border-color: var(--saffron);
      background-color: #ffffff;
      box-shadow: 0 0 0 3px rgba(217, 119, 6, 0.15);
    }

    .inline-input.nick {
      font-weight: 600;
    }

    .inline-select.status-unreg {
      background-color: var(--red-bg);
      color: var(--red-text);
      border-color: var(--red-border);
      font-weight: 600;
    }

    .inline-select.status-assigned {
      background-color: var(--blue-bg);
      color: var(--blue-text);
      border-color: var(--blue-border);
      font-weight: 600;
    }

    /* Bouton bascule statut Confirmé / Incertain (!) */
    .status-toggle {
      padding: 6px 12px;
      border-radius: 999px;
      font-size: 0.78rem;
      font-weight: 700;
      cursor: pointer;
      border: 1px solid transparent;
      width: 118px;
      text-align: center;
      transition: transform 0.05s, opacity 0.15s;
    }

    .status-toggle:hover {
      opacity: 0.9;
    }

    .status-toggle.confirmed {
      background-color: var(--green-bg);
      color: var(--green-text);
      border-color: var(--green-border);
    }

    .status-toggle.uncertain {
      background-color: var(--orange-bg);
      color: var(--orange-text);
      border-color: var(--orange-border);
    }

    .btn-del-row {
      padding: 6px 10px;
      border-radius: 8px;
      border: 1px solid var(--border-color);
      background: #ffffff;
      color: var(--text-muted);
      font-size: 0.78rem;
      font-weight: 600;
      cursor: pointer;
    }

    .btn-del-row:hover {
      background: var(--red-bg);
      color: var(--red-text);
      border-color: var(--red-border);
    }

    .btn-del-row.confirming {
      background: #dc2626;
      color: #ffffff;
      border-color: #dc2626;
    }

    /* Affichage Nom complet en gras + Pseudo en dessous + Badges infos & notes */
    .person-cell-trigger {
      cursor: pointer;
      display: flex;
      flex-direction: column;
      gap: 3px;
      padding: 4px 6px;
      border-radius: 8px;
      transition: background-color 0.15s;
    }

    .person-cell-trigger:hover {
      background-color: #fef3c7;
    }

    .person-fullname {
      font-weight: 700;
      font-size: 0.92rem;
      color: var(--text-main);
    }

    .person-fullname.missing {
      color: var(--text-muted);
      font-style: italic;
      font-weight: 600;
    }

    .person-pseudo-row {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 6px;
    }

    .pseudo-badge {
      display: inline-block;
      font-size: 0.76rem;
      font-weight: 600;
      color: #92400e;
      background-color: #fef3c7;
      border: 1px solid #fcd34d;
      padding: 1px 8px;
      border-radius: 999px;
    }

    .meta-mini-badge {
      font-size: 0.73rem;
      color: var(--text-muted);
      background: var(--bg-muted);
      border: 1px solid var(--border-color);
      padding: 1px 7px;
      border-radius: 6px;
    }

    .note-preview {
      font-size: 0.76rem;
      color: #075985;
      background: #e0f2fe;
      border-left: 3px solid #0284c7;
      padding: 3px 8px;
      border-radius: 4px;
      margin-top: 2px;
      max-width: 340px;
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }

    .van-select-badge {
      font-weight: 700;
    }
    .van-select-badge.v1 { background-color: #dbeafe; color: #1e40af; border-color: #93c5fd; }
    .van-select-badge.v2 { background-color: #dcfce7; color: #166534; border-color: #86efac; }
    .van-select-badge.v3 { background-color: #fef3c7; color: #92400e; border-color: #fcd34d; }
    .van-select-badge.v4 { background-color: #f3e8ff; color: #6b21a8; border-color: #d8b4fe; }
    .van-select-badge.v5 { background-color: #ffe4e6; color: #9f1239; border-color: #fda4af; }

    .van-banner {
      background: var(--bg-card);
      border: 1px solid var(--border-color);
      border-left: 5px solid var(--saffron);
      border-radius: var(--radius);
      padding: 14px 18px;
      margin-bottom: 14px;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      box-shadow: var(--shadow-sm);
    }

    /* Fenêtre Modale (Fiche Complète & Notes) */
    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(24, 24, 27, 0.65);
      z-index: 100;
      display: none;
      align-items: center;
      justify-content: center;
      padding: 16px;
      overflow-y: auto;
    }

    .modal-backdrop.open {
      display: flex;
    }

    .modal-dialog {
      background: var(--bg-card);
      border-radius: 16px;
      width: 100%;
      max-width: 680px;
      max-height: 92vh;
      overflow-y: auto;
      box-shadow: 0 20px 40px rgba(0, 0, 0, 0.25);
      border: 1px solid var(--border-color);
      animation: fadeIn 0.18s ease;
    }

    .modal-header {
      background: var(--bg-header);
      color: #ffffff;
      padding: 16px 20px;
      border-bottom: 3px solid var(--saffron);
      display: flex;
      align-items: center;
      justify-content: space-between;
      position: sticky;
      top: 0;
      z-index: 5;
    }

    .modal-header h3 {
      font-size: 1.05rem;
      font-weight: 700;
    }

    .modal-close {
      background: rgba(255, 255, 255, 0.12);
      border: none;
      color: #ffffff;
      width: 32px;
      height: 32px;
      border-radius: 8px;
      font-size: 1.1rem;
      cursor: pointer;
    }

    .modal-body {
      padding: 20px;
      display: flex;
      flex-direction: column;
      gap: 14px;
    }

    .form-grid-2 {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 12px;
    }

    @media (max-width: 560px) {
      .form-grid-2 {
        grid-template-columns: 1fr;
      }
    }

    .form-field {
      display: flex;
      flex-direction: column;
      gap: 5px;
    }

    .form-field label {
      font-size: 0.78rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.03em;
      color: var(--text-muted);
    }

    .textarea-control {
      width: 100%;
      min-height: 96px;
      padding: 10px 12px;
      border-radius: 10px;
      border: 1px solid #d6d3d1;
      font-family: inherit;
      font-size: 0.9rem;
      resize: vertical;
    }

    .textarea-control:focus {
      outline: none;
      border-color: var(--saffron);
      box-shadow: 0 0 0 3px rgba(217, 119, 6, 0.18);
    }

    .modal-footer {
      padding: 14px 20px;
      background: var(--bg-muted);
      border-top: 1px solid var(--border-color);
      display: flex;
      justify-content: flex-end;
      gap: 10px;
    }

    /* Onglet 2 : Gestion des Comptes */
    .accounts-panel-card {
      background: var(--bg-card);
      border: 1px solid var(--border-color);
      border-radius: var(--radius);
      padding: 20px;
      box-shadow: var(--shadow-sm);
    }

    .add-account-form {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      margin-bottom: 20px;
      padding-bottom: 16px;
      border-bottom: 1px solid var(--border-color);
    }

    .add-account-form input {
      flex: 1;
      min-width: 240px;
    }

    .account-item {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 10px;
      padding: 10px 12px;
      border: 1px solid var(--border-color);
      border-radius: 10px;
      margin-bottom: 8px;
      background: #fafaf9;
    }

    .account-index {
      width: 30px;
      height: 30px;
      border-radius: 8px;
      background: var(--bg-header);
      color: #fde68a;
      font-size: 0.8rem;
      font-weight: 700;
      display: flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
    }

    .account-name-input {
      flex: 1;
      min-width: 220px;
      padding: 8px 12px;
      border-radius: 8px;
      border: 1px solid #d6d3d1;
      background: #ffffff;
      font-size: 0.9rem;
      font-weight: 600;
      color: var(--text-main);
    }

    .account-name-input:focus {
      outline: none;
      border-color: var(--saffron);
      box-shadow: 0 0 0 3px rgba(217, 119, 6, 0.15);
    }

    .badge-count {
      padding: 6px 12px;
      border-radius: 999px;
      background: var(--saffron-light);
      color: #92400e;
      border: 1px solid var(--saffron-border);
      font-size: 0.8rem;
      font-weight: 700;
      cursor: pointer;
    }

    .badge-count:hover {
      background: #fde68a;
    }

    /* Onglet 3 : Noms du PDF */
    .pdf-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
      gap: 10px;
      margin-top: 14px;
    }

    .pdf-item {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      padding: 10px 12px;
      border: 1px solid var(--border-color);
      border-radius: 10px;
      background: #fafaf9;
      font-size: 0.85rem;
      font-weight: 500;
    }

    .pdf-item span {
      word-break: break-word;
    }

    /* Toast Notification */
    #toast-box {
      position: fixed;
      bottom: 20px;
      right: 20px;
      z-index: 999;
      display: flex;
      flex-direction: column;
      gap: 8px;
      pointer-events: none;
    }

    .toast-msg {
      background: #18181b;
      color: #ffffff;
      border-left: 4px solid var(--saffron);
      padding: 10px 16px;
      border-radius: 10px;
      font-size: 0.85rem;
      font-weight: 500;
      box-shadow: var(--shadow-md);
      animation: fadeIn 0.2s ease;
    }

    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(6px); }
      to { opacity: 1; transform: translateY(0); }
    }

    .empty-msg {
      text-align: center;
      padding: 36px 16px;
      color: var(--text-muted);
      font-size: 0.92rem;
    }
  </style>
</head>
<body>

  <!-- En-tête -->
  <header class="app-header">
    <div class="header-inner">
      <div class="brand">
        <div class="brand-icon">ॐ</div>
        <div>
          <div class="brand-title">
            Yathirai Sabarimala — Gestion des Participants &amp; Comptes
            <span class="badge-mantra">Swamiye Saranam Ayyappa</span>
          </div>
          <div class="brand-sub">Page web collaborative • Modifications partagées en temps réel</div>
        </div>
      </div>
      <div class="save-status">
        <span class="save-dot"></span>
        <span id="storage-indicator">Synchronisation en direct active</span>
      </div>
    </div>
  </header>

  <!-- Barre de navigation du site internet -->
  <nav class="site-nav" aria-label="Navigation du site">
    <div class="site-nav-inner">
      <div class="site-nav-links">
        <button type="button" id="site-nav-home" class="site-nav-btn active" onclick="scrollToSiteSection('site-hero-section')">
          Accueil
        </button>
        <button type="button" id="site-nav-participants" class="site-nav-btn" onclick="switchTab('all')">
          Participants &amp; Vans
        </button>
        <button type="button" id="site-nav-accounts" class="site-nav-btn" onclick="switchTab('accounts')">
          Comptes
        </button>
        <button type="button" id="site-nav-pdf" class="site-nav-btn" onclick="switchTab('pdf')">
          Référence PDF
        </button>
      </div>
      <div class="btn-group" style="padding: 6px 0;">
        <span id="site-url-display" style="font-size: 0.78rem; color: #e7e5e4; background: rgba(255,255,255,0.08); padding: 5px 10px; border-radius: 8px; max-width: 260px; overflow: hidden; text-overflow: ellipsis; white-space: nowrap;"></span>
        <button type="button" class="btn btn-outline" style="padding: 6px 10px; font-size: 0.78rem;" onclick="copySiteLink()">
          Copier le lien
        </button>
        <button type="button" class="btn btn-saffron" style="padding: 6px 12px; font-size: 0.8rem;" onclick="openWhatsAppShare()">
          Partager le site sur WhatsApp
        </button>
      </div>
    </div>
  </nav>

  <main class="container">

    <!-- Bandeau d'accueil du site -->
    <section id="site-hero-section" class="site-hero" aria-label="Présentation">
      <div>
        <h1>Portail Yathirai Sabarimala</h1>
        <p>
          Espace web centralisé pour organiser les pèlerins, répartir les passagers par véhicule (Van),
          suivre les comptes d'enregistrement et consulter les références PDF.
        </p>
      </div>
      <div class="btn-group">
        <button type="button" class="btn btn-primary" onclick="switchTab('all'); addParticipant();">
          + Nouvelle personne
        </button>
        <button type="button" class="btn btn-outline" onclick="switchTab('all'); addNewVan();">
          + Nouveau Van
        </button>
      </div>
    </section>

    <!-- 4 Compteurs -->
    <section class="stats-grid" aria-label="Compteurs">
      <div class="stat-card">
        <span class="stat-label">Total participants</span>
        <div class="stat-value-row">
          <span class="stat-value" id="stat-total">54</span>
          <span class="stat-hint">Liste complète</span>
        </div>
      </div>
      <div class="stat-card green">
        <span class="stat-label">Confirmés</span>
        <div class="stat-value-row">
          <span class="stat-value" id="stat-confirmed">0</span>
          <span class="stat-hint">Sans (!)</span>
        </div>
      </div>
      <div class="stat-card orange">
        <span class="stat-label">Incertains (!)</span>
        <div class="stat-value-row">
          <span class="stat-value" id="stat-uncertain">0</span>
          <span class="stat-hint">À confirmer</span>
        </div>
      </div>
      <div class="stat-card blue">
        <span class="stat-label">Noms renseignés</span>
        <div class="stat-value-row">
          <span class="stat-value" id="stat-completed">0</span>
          <span class="stat-hint">Nom / Prénom</span>
        </div>
      </div>
    </section>

    <!-- Onglets : Tous, Vans dynamiques, Non assignés, Comptes, PDF -->
    <nav class="tabs-bar" id="main-tabs-bar" aria-label="Navigation principale">
      <!-- Rempli dynamiquement selon les Vans actifs -->
    </nav>

    <!-- ====================================================================
         ONGLET 1 : PARTICIPANTS (TOUS & PAR VAN)
         ==================================================================== -->
    <section id="panel-participants" class="tab-panel active">
      <!-- Bannière contextuelle quand un onglet Van est sélectionné -->
      <div id="van-context-banner" class="van-banner" style="display: none;">
        <div>
          <h2 id="van-banner-title" style="font-size: 1.05rem; font-weight: 800;">Van 1</h2>
          <p id="van-banner-sub" style="font-size: 0.84rem; color: var(--text-muted);">0 passager assigné</p>
        </div>
        <div class="btn-group">
          <button type="button" class="btn btn-outline" onclick="toggleRenameVanBox()">
            ✏️ Renommer ce Van
          </button>
          <button type="button" class="btn btn-saffron" onclick="addNewVan()">
            + Nouveau Van
          </button>
          <button type="button" class="btn btn-green" onclick="copyCurrentVanWhatsApp()">
            Copier la liste de ce Van
          </button>
        </div>
      </div>

      <!-- Formulaire inline pour renommer le Van actif sans prompt/alert -->
      <div id="rename-van-box" class="toolbar" style="display: none;">
        <div class="toolbar-row">
          <div style="flex: 1; min-width: 220px;">
            <label for="rename-van-input" style="font-size: 0.78rem; font-weight: 700; color: var(--text-muted); display: block; margin-bottom: 4px;">
              Nouveau nom du Van :
            </label>
            <input type="text" id="rename-van-input" class="input-control" placeholder="Ex: Van Tempo Rouge, Van Kerala 1..." />
          </div>
          <div class="btn-group" style="align-self: flex-end;">
            <button type="button" class="btn btn-saffron" onclick="confirmRenameCurrentVan()">Valider le nom</button>
            <button type="button" class="btn btn-outline" onclick="toggleRenameVanBox(false)">Annuler</button>
          </div>
        </div>
      </div>

      <div class="toolbar">
        <div class="toolbar-row">
          <div class="search-box">
            <input type="text" id="search-input" class="input-control"
              placeholder="Rechercher par numéro, nom, prénom, pseudo, téléphone, N° ID ou compte..."
              oninput="onSearchChange(this.value)" />
          </div>

          <div class="btn-group">
            <div class="add-menu-wrap" id="add-menu-wrap">
              <button type="button" class="btn btn-primary" onclick="toggleAddMenu(event)">
                + Ajouter ▾
              </button>
              <div class="add-menu-dropdown" id="add-menu-dropdown" role="menu">
                <button type="button" class="add-menu-item" role="menuitem" onclick="chooseAddOption('person')">
                  <span>👤</span>
                  <span>Personne</span>
                </button>
                <button type="button" class="add-menu-item" role="menuitem" onclick="chooseAddOption('van')">
                  <span>🚐</span>
                  <span>Van</span>
                </button>
                <button type="button" class="add-menu-item" role="menuitem" onclick="chooseAddOption('account')">
                  <span>🧾</span>
                  <span>Compte</span>
                </button>
              </div>
            </div>
            <button type="button" class="btn btn-green" onclick="copyForWhatsApp()">
              Copier pour WhatsApp
            </button>
            <button type="button" class="btn btn-green" onclick="openWhatsAppShare()">
              Partager le lien WhatsApp
            </button>
            <button type="button" class="btn btn-saffron" onclick="exportCSV()">
              Exporter CSV
            </button>
            <button type="button" class="btn btn-outline" onclick="exportBackupJSON()">
              Sauvegarder JSON
            </button>
            <button type="button" class="btn btn-outline" onclick="triggerImportJSON()">
              Importer JSON
            </button>
            <input type="file" id="import-json-input" accept=".json,application/json" style="display: none;" onchange="importBackupJSON(event)" />
            <button type="button" class="btn btn-danger-outline" onclick="toggleResetConfirm(true)">
              Réinitialiser
            </button>
          </div>
        </div>

        <!-- Confirmation de réinitialisation sans confirm() -->
        <div id="reset-banner" class="confirm-banner">
          <p>Restaurer les 54 participants et les 16 comptes d'origine ? Vos modifications actuelles seront remplacées.</p>
          <div class="btn-group">
            <button type="button" class="btn btn-outline" onclick="toggleResetConfirm(false)">Annuler</button>
            <button type="button" class="btn btn-danger" onclick="resetAllData()">Oui, réinitialiser</button>
          </div>
        </div>

        <div class="toolbar-row">
          <div class="filter-pills">
            <button type="button" class="pill-btn active" data-status="all" onclick="setStatusFilter('all', this)">Tous</button>
            <button type="button" class="pill-btn" data-status="confirmed" onclick="setStatusFilter('confirmed', this)">Confirmés</button>
            <button type="button" class="pill-btn" data-status="uncertain" onclick="setStatusFilter('uncertain', this)">Incertains (!)</button>
            <button type="button" class="pill-btn" data-status="unregistered" onclick="setStatusFilter('unregistered', this)">Pas inscrits</button>
            <button type="button" class="pill-btn" data-status="hasnotes" onclick="setStatusFilter('hasnotes', this)">Avec notes</button>
          </div>

          <div class="account-filter-wrap">
            <label for="account-filter">Compte :</label>
            <select id="account-filter" class="select-control" onchange="onAccountFilterChange(this.value)">
              <option value="all">Tous les comptes</option>
            </select>
          </div>
        </div>
      </div>

      <div class="table-card">
        <div class="table-responsive">
          <table>
            <thead>
              <tr>
                <th style="width: 52px; text-align: center;">#</th>
                <th style="width: 29%;">Nom complet &amp; Pseudo</th>
                <th style="width: 16%;">Infos (Âge / ID / Tél)</th>
                <th style="width: 175px; min-width: 175px;">Véhicule / Van</th>
                <th style="width: 21%;">Compte d'enregistrement</th>
                <th style="width: 118px; text-align: center;">Statut</th>
                <th style="width: 165px; text-align: right;">Actions</th>
              </tr>
            </thead>
            <tbody id="participants-tbody">
              <!-- Rempli immédiatement au chargement -->
            </tbody>
          </table>
        </div>
        <div id="participants-empty" class="empty-msg" style="display: none;">
          Aucun participant ne correspond à ce filtre.
        </div>
      </div>
    </section>

    <!-- ====================================================================
         ONGLET 2 : COMPTES D'ENREGISTREMENT
         ==================================================================== -->
    <section id="panel-accounts" class="tab-panel">
      <div class="accounts-panel-card">
        <h2 style="font-size: 1.05rem; margin-bottom: 4px;">Gestion des comptes d'enregistrement</h2>
        <p style="font-size: 0.85rem; color: var(--text-muted); margin-bottom: 16px;">
          Ajoute ou modifie un compte, puis déroule sa liste pour voir et affecter les personnes (Van, compte, statut ou ouverture de la fiche complète).
        </p>

        <form class="add-account-form" onsubmit="event.preventDefault(); addAccount();">
          <input type="text" id="new-account-input" class="input-control"
            placeholder="Nom du nouveau compte ou adresse e-mail (ex: nouveau@gmail.com)..." />
          <button type="submit" class="btn btn-saffron">+ Ajouter un compte</button>
        </form>

        <div id="accounts-list">
          <!-- Liste des comptes rendue dynamiquement -->
        </div>
      </div>
    </section>

    <!-- ====================================================================
         ONGLET 3 : NOMS DU PDF (RÉFÉRENCE)
         ==================================================================== -->
    <section id="panel-pdf" class="tab-panel">
      <div class="accounts-panel-card">
        <div class="toolbar-row" style="margin-bottom: 12px;">
          <div>
            <h2 style="font-size: 1.05rem;">Noms &amp; références extraits du PDF</h2>
            <p style="font-size: 0.85rem; color: var(--text-muted);">
              Clique sur « Copier » à côté d'un nom pour le coller directement dans le tableau des participants.
            </p>
          </div>
          <div style="min-width: 240px;">
            <input type="text" id="pdf-search-input" class="input-control"
              placeholder="Filtrer les noms du PDF..." oninput="renderPdfList()" />
          </div>
        </div>

        <div id="pdf-list-grid" class="pdf-grid">
          <!-- Liste PDF rendue dynamiquement -->
        </div>
      </div>
    </section>

  </main>

  <!-- Pied de page du site internet -->
  <footer class="site-footer">
    <div class="site-footer-inner">
      <div><strong>Yathirai Sabarimala</strong> • Portail de gestion des pèlerins, Vans &amp; comptes</div>
      <div>Swamiye Saranam Ayyappa • Modifications appliquées en direct sur la page</div>
    </div>
  </footer>

  <!-- Notifications Toast -->
  <div id="toast-box"></div>

  <!-- ======================================================================
       FENÊTRE MODALE : FICHE COMPLÈTE & NOTES DE LA PERSONNE
       ====================================================================== -->
  <div id="person-modal" class="modal-backdrop" onclick="if(event.target===this) closePersonModal()">
    <div class="modal-dialog" role="dialog" aria-modal="true" aria-labelledby="modal-person-title">
      <div class="modal-header">
        <h3 id="modal-person-title">Modifier la fiche du participant</h3>
        <button type="button" class="modal-close" onclick="closePersonModal()" aria-label="Fermer">✕</button>
      </div>

      <form id="person-edit-form" onsubmit="event.preventDefault(); savePersonModal();">
        <div class="modal-body">
          <input type="hidden" id="edit-id" />

          <div class="form-grid-2">
            <div class="form-field">
              <label for="edit-lastname">Nom de famille</label>
              <input type="text" id="edit-lastname" class="input-control" placeholder="Ex: MUTHUKUMARASAMY" />
            </div>
            <div class="form-field">
              <label for="edit-firstname">Prénom</label>
              <input type="text" id="edit-firstname" class="input-control" placeholder="Ex: SRI KANTH I" />
            </div>
          </div>

          <div class="form-grid-2">
            <div class="form-field">
              <label for="edit-pseudo">Pseudo / Repère (affiché sous le nom)</label>
              <input type="text" id="edit-pseudo" class="input-control" placeholder="Ex: Gurusami Srikanth" />
            </div>
            <div class="form-field">
              <label for="edit-van">Affectation Van</label>
              <select id="edit-van" class="select-control">
                <!-- Rempli dynamiquement avec les Vans actifs -->
              </select>
            </div>
          </div>

          <div class="form-grid-2">
            <div class="form-field">
              <label for="edit-birthdate">Date de naissance</label>
              <input type="date" id="edit-birthdate" class="input-control" onchange="onBirthdateChange()" />
            </div>
            <div class="form-field">
              <label for="edit-age">Âge (calculé ou manuel)</label>
              <input type="text" id="edit-age" class="input-control" placeholder="Ex: 42 ans" />
            </div>
          </div>

          <div class="form-grid-2">
            <div class="form-field">
              <label for="edit-gender">Genre</label>
              <select id="edit-gender" class="select-control">
                <option value="">Non précisé</option>
                <option value="Homme">Homme</option>
                <option value="Femme">Femme</option>
                <option value="Garçon">Garçon</option>
                <option value="Fille">Fille</option>
              </select>
            </div>
            <div class="form-field">
              <label for="edit-idnumber">N° ID / Passeport / Aadhaar</label>
              <input type="text" id="edit-idnumber" class="input-control" placeholder="Ex: 19AB12345" />
            </div>
          </div>

          <div class="form-grid-2">
            <div class="form-field">
              <label for="edit-phone">Numéro de téléphone</label>
              <input type="tel" id="edit-phone" class="input-control" placeholder="Ex: +33 6 12 34 56 78" />
            </div>
            <div class="form-field">
              <label for="edit-status">Statut de participation</label>
              <select id="edit-status" class="select-control">
                <option value="confirmed">Confirmé</option>
                <option value="uncertain">Incertain (!)</option>
              </select>
            </div>
          </div>

          <div class="form-grid-2">
            <div class="form-field">
              <label for="edit-account">Compte d'enregistrement</label>
              <select id="edit-account" class="select-control" onchange="onModalAccountSelect(this.value)">
                <!-- Rempli dynamiquement -->
              </select>
            </div>
            <div class="form-field" id="edit-custom-account-wrap" style="display: none;">
              <label for="edit-custom-account">Saisie libre du compte</label>
              <input type="text" id="edit-custom-account" class="input-control" placeholder="Nom ou e-mail du compte..." />
            </div>
          </div>

          <div class="form-field">
            <label for="edit-notes">Notes sur la personne (paiement, irimudi, régime, chambre, santé...)</label>
            <textarea id="edit-notes" class="textarea-control" placeholder="Écris ici tes notes sur cette personne..."></textarea>
          </div>
        </div>

        <div class="modal-footer">
          <button type="button" class="btn btn-outline" onclick="closePersonModal()">Annuler</button>
          <button type="submit" class="btn btn-saffron">Enregistrer la fiche</button>
        </div>
      </form>
    </div>
  </div>

  <script>
    /* ==========================================================================
       1. DONNÉES PAR DÉFAUT (16 COMPTES + 54 PARTICIPANTS + NOMS DU PDF)
       ========================================================================== */
    const DEFAULT_ACCOUNTS = [
      "gajanandbaskaran@gmail.com",
      "BALASUNTHARAM NANDAGODA",
      "gajanand@tamilarvanki.com",
      "CHANDRAKANTH GANESARAJAH",
      "grerrardalex@gmail.com",
      "Naje86@hotmail.com",
      "ARUMUGAM KUMARASAMY",
      "Kamalam.baskaran4",
      "APPUTHURAI EP SANTHIRALINGAM",
      "LE MILTA94",
      "NAJEEVITH1",
      "SHAROU2008",
      "GAJAN BASKARAN compte",
      "ARUNASALAM SATHANANTHAN",
      "GAJAN COMPTE",
      "tharshan compte"
    ];

    const DEFAULT_VANS = ["Van 1", "Van 2", "Van 3", "Van 4"];

    const DEFAULT_PARTICIPANTS = [
      { id: 1, number: 1, lastName: "MUTHUKUMARASAMY", firstName: "SRI KANTH I", pseudo: "Gurusami Srikanth", birthDate: "", age: "", gender: "Homme", idNumber: "", phone: "", van: "", compte: "", incertain: true, notes: "" },
      { id: 2, number: 2, lastName: "SINNARASA", firstName: "SRISANKAR", pseudo: "Sri Sankar", birthDate: "", age: "", gender: "Homme", idNumber: "", phone: "", van: "", compte: "", incertain: false, notes: "" },
      { id: 3, number: 3, lastName: "SRIRAJAMOORTHY", firstName: "JUKENTHIRAN", pseudo: "Yugan", birthDate: "", age: "", gender: "Homme", idNumber: "", phone: "", van: "", compte: "", incertain: true, notes: "" },
      { id: 4, number: 4, lastName: "", firstName: "", pseudo: "Niru", birthDate: "", age: "", gender: "", idNumber: "", phone: "", van: "", compte: "Pas inscrit", incertain: false, notes: "" },
      { id: 5, number: 5, lastName: "RASATHURAI", firstName: "DAYAS", pseudo: "Dayas", birthDate: "", age: "", gender: "Homme", idNumber: "", phone: "", van: "", compte: "", incertain: false, notes: "" },
      { id: 6, number: 6, lastName: "", firstName: "", pseudo: "Guna", birthDate: "", age: "", gender: "", idNumber: "", phone: "", van: "", compte: "Pas inscrit", incertain: false, notes: "Pas sur la liste d'inscription" },
      { id: 7, number: 7, lastName: "PUSHPARAJAH", firstName: "NAJEEVITH I", pseudo: "Naj", birthDate: "", age: "", gender: "Homme", idNumber: "", phone: "", van: "", compte: "gajanandbaskaran@gmail.com", incertain: false, notes: "" },
      { id: 8, number: 8, lastName: "RAVICHANDRAN", firstName: "ARTHEESAN", pseudo: "Athee", birthDate: "", age: "", gender: "Homme", idNumber: "", phone: "", van: "", compte: "tharshan compte", incertain: false, notes: "" },
      { id: 9, number: 9, lastName: "THIAGARAJAH", firstName: "SIVANESAN I", pseudo: "Nesan", birthDate: "", age: "", gender: "Homme", idNumber: "", phone: "", van: "", compte: "gajanandbaskaran@gmail.com", incertain: false, notes: "" },
      { id: 10, number: 10, lastName: "", firstName: "", pseudo: "Kannan", birthDate: "", age: "", gender: "", idNumber: "", phone: "", van: "", compte: "", incertain: false, notes: "" },
      { id: 11, number: 11, lastName: "", firstName: "", pseudo: "Perumal", birthDate: "", age: "", gender: "", idNumber: "", phone: "", van: "", compte: "", incertain: false, notes: "" },
      { id: 12, number: 12, lastName: "", firstName: "", pseudo: "Mugunthan", birthDate: "", age: "", gender: "", idNumber: "", phone: "", van: "", compte: "", incertain: false, notes: "" },
      { id: 13, number: 13, lastName: "", firstName: "", pseudo: "Amma", birthDate: "", age: "", gender: "Femme", idNumber: "", phone: "", van: "", compte: "", incertain: false, notes: "" },
      { id: 14, number: 14, lastName: "PASKARAN", firstName: "VINOTH", pseudo: "Vinoth", birthDate: "", age: "", gender: "Homme", idNumber: "", phone: "", van: "", compte: "", incertain: true, notes: "" },
      { id: 15, number: 15, lastName: "", firstName: "", pseudo: "Kamsan", birthDate: "", age: "", gender: "", idNumber: "", phone: "", van: "", compte: "", incertain: false, notes: "" },
      { id: 16, number: 16, lastName: "", firstName: "", pseudo: "Babu", birthDate: "", age: "", gender: "", idNumber: "", phone: "", van: "", compte: "", incertain: false, notes: "" },
      { id: 17, number: 17, lastName: "", firstName: "", pseudo: "Siva", birthDate: "", age: "", gender: "", idNumber: "", phone: "", van: "", compte: "", incertain: false, notes: "" },
      { id: 18, number: 18, lastName: "SIVAYOGESWARAN", firstName: "JASOTHA", pseudo: "Yasotha aunty", birthDate: "", age: "", gender: "Femme", idNumber: "", phone: "", van: "", compte: "", incertain: false, notes: "" },
      { id: 19, number: 19, lastName: "SATHASIVAM", firstName: "SIVAKUMAR", pseudo: "Sivakumar", birthDate: "", age: "", gender: "Homme", idNumber: "", phone: "", van: "", compte: "", incertain: false, notes: "" },
      { id: 20, number: 20, lastName: "SIVASAMI EP SIVAKUMAR", firstName: "KALAICHCHELVI", pseudo: "Sivakumar kala akka", birthDate: "", age: "", gender: "Femme", idNumber: "", phone: "", van: "", compte: "", incertain: false, notes: "" },
      { id: 21, number: 21, lastName: "THILLIAMPALAM", firstName: "KOKULARAM", pseudo: "Kogulan", birthDate: "", age: "", gender: "Homme", idNumber: "", phone: "", van: "", compte: "", incertain: false, notes: "" },
      { id: 22, number: 22, lastName: "SRIRAJASEKARAN", firstName: "SUTHARSAN", pseudo: "Tharshan", birthDate: "", age: "", gender: "Homme", idNumber: "", phone: "", van: "", compte: "tharshan compte", incertain: false, notes: "" },
      { id: 23, number: 23, lastName: "", firstName: "", pseudo: "Manookaran pandi", birthDate: "", age: "", gender: "", idNumber: "", phone: "", van: "", compte: "", incertain: false, notes: "" },
      { id: 24, number: 24, lastName: "GOWRY", firstName: "", pseudo: "Howry", birthDate: "", age: "", gender: "", idNumber: "", phone: "", van: "", compte: "", incertain: false, notes: "" },
      { id: 25, number: 25, lastName: "SELLAIYA", firstName: "MALLIGAVATHY", pseudo: "Maligamma", birthDate: "", age: "", gender: "Femme", idNumber: "", phone: "", van: "", compte: "", incertain: false, notes: "" },
      { id: 26, number: 26, lastName: "", firstName: "", pseudo: "Thushiyanthan", birthDate: "", age: "", gender: "", idNumber: "", phone: "", van: "", compte: "", incertain: false, notes: "" },
      { id: 27, number: 27, lastName: "SINTHUJAN", firstName: "ITHURSAN", pseudo: "Ithushan", birthDate: "", age: "", gender: "Homme", idNumber: "", phone: "", van: "", compte: "", incertain: false, notes: "" },
      { id: 28, number: 28, lastName: "NANDAGOPAN", firstName: "BALASUNTHARAM", pseudo: "Bala", birthDate: "", age: "", gender: "Homme", idNumber: "", phone: "", van: "", compte: "", incertain: false, notes: "" },
      { id: 29, number: 29, lastName: "", firstName: "", pseudo: "Vellayama", birthDate: "", age: "", gender: "", idNumber: "", phone: "", van: "", compte: "", incertain: false, notes: "" },
      { id: 30, number: 30, lastName: "", firstName: "", pseudo: "America", birthDate: "", age: "", gender: "", idNumber: "", phone: "", van: "", compte: "", incertain: false, notes: "" },
      { id: 31, number: 31, lastName: "SRIRAJAMOORTHY", firstName: "", pseudo: "Moorthy", birthDate: "", age: "", gender: "Homme", idNumber: "", phone: "", van: "", compte: "", incertain: true, notes: "" },
      { id: 32, number: 32, lastName: "", firstName: "", pseudo: "Nirujan thivakar", birthDate: "", age: "", gender: "", idNumber: "", phone: "", van: "", compte: "", incertain: false, notes: "" },
      { id: 33, number: 33, lastName: "", firstName: "", pseudo: "Ramesh", birthDate: "", age: "", gender: "", idNumber: "", phone: "", van: "", compte: "", incertain: false, notes: "" },
      { id: 34, number: 34, lastName: "THIVA", firstName: "", pseudo: "Thiva", birthDate: "", age: "", gender: "", idNumber: "", phone: "", van: "", compte: "", incertain: false, notes: "" },
      { id: 35, number: 35, lastName: "", firstName: "", pseudo: "Stephane", birthDate: "", age: "", gender: "", idNumber: "", phone: "", van: "", compte: "", incertain: false, notes: "" },
      { id: 36, number: 36, lastName: "RATNAM EP", firstName: "VATHANY", pseudo: "Vathany", birthDate: "", age: "", gender: "Femme", idNumber: "", phone: "", van: "", compte: "", incertain: false, notes: "" },
      { id: 37, number: 37, lastName: "ARUNASALAM", firstName: "SATHANANTHAN", pseudo: "Sathanathan", birthDate: "", age: "", gender: "Homme", idNumber: "", phone: "", van: "", compte: "", incertain: false, notes: "" },
      { id: 38, number: 38, lastName: "THARMAGULASINGAM", firstName: "INTHIRANEE", pseudo: "Inthirani", birthDate: "", age: "", gender: "Femme", idNumber: "", phone: "", van: "", compte: "", incertain: false, notes: "" },
      { id: 39, number: 39, lastName: "SIVAPARAN", firstName: "THISOKAN", pseudo: "Thiso", birthDate: "", age: "", gender: "Homme", idNumber: "", phone: "", van: "", compte: "", incertain: true, notes: "" },
      { id: 40, number: 40, lastName: "ROY", firstName: "SHUBBHRONIL", pseudo: "Roy pamba", birthDate: "", age: "", gender: "Homme", idNumber: "", phone: "", van: "", compte: "", incertain: false, notes: "" },
      { id: 41, number: 41, lastName: "RAJARATNAM", firstName: "RATNAKUMAR", pseudo: "Ratnam", birthDate: "", age: "", gender: "Homme", idNumber: "", phone: "", van: "", compte: "", incertain: false, notes: "" },
      { id: 42, number: 42, lastName: "LOGARASA", firstName: "PARTHEEPAN", pseudo: "Loganathan", birthDate: "", age: "", gender: "Homme", idNumber: "", phone: "", van: "", compte: "", incertain: false, notes: "" },
      { id: 43, number: 43, lastName: "", firstName: "", pseudo: "Piranavan (thiso)", birthDate: "", age: "", gender: "", idNumber: "", phone: "", van: "", compte: "", incertain: false, notes: "" },
      { id: 44, number: 44, lastName: "", firstName: "", pseudo: "Kamala akka", birthDate: "", age: "", gender: "Femme", idNumber: "", phone: "", van: "", compte: "Kamalam.baskaran4", incertain: false, notes: "" },
      { id: 45, number: 45, lastName: "GS", firstName: "KISHANTH", pseudo: "Kajanath mini gs", birthDate: "", age: "", gender: "Homme", idNumber: "", phone: "", van: "", compte: "", incertain: false, notes: "" },
      { id: 46, number: 46, lastName: "", firstName: "", pseudo: "Vasi", birthDate: "", age: "", gender: "", idNumber: "", phone: "", van: "", compte: "", incertain: false, notes: "" },
      { id: 47, number: 47, lastName: "PUSHPARASA", firstName: "RISHIKANTH", pseudo: "Rishi", birthDate: "", age: "", gender: "Homme", idNumber: "", phone: "", van: "", compte: "", incertain: false, notes: "" },
      { id: 48, number: 48, lastName: "", firstName: "", pseudo: "Sithapu", birthDate: "", age: "", gender: "", idNumber: "", phone: "", van: "", compte: "", incertain: false, notes: "" },
      { id: 49, number: 49, lastName: "", firstName: "", pseudo: "Sasi", birthDate: "", age: "", gender: "", idNumber: "", phone: "", van: "", compte: "", incertain: false, notes: "" },
      { id: 50, number: 50, lastName: "CHANDRAKANT", firstName: "SARUJAN", pseudo: "Sanujan", birthDate: "", age: "", gender: "Homme", idNumber: "", phone: "", van: "", compte: "", incertain: false, notes: "" },
      { id: 51, number: 51, lastName: "BASKARAN", firstName: "GAJAN", pseudo: "Kajan", birthDate: "", age: "", gender: "Homme", idNumber: "", phone: "", van: "", compte: "GAJAN COMPTE", incertain: false, notes: "" },
      { id: 52, number: 52, lastName: "", firstName: "", pseudo: "Thivi", birthDate: "", age: "", gender: "", idNumber: "", phone: "", van: "", compte: "", incertain: false, notes: "" },
      { id: 53, number: 53, lastName: "GNARATNAM", firstName: "GOWRISHAN", pseudo: "Gowrisan", birthDate: "", age: "", gender: "Homme", idNumber: "", phone: "", van: "", compte: "", incertain: false, notes: "" },
      { id: 54, number: 54, lastName: "VIJAYARATNAM", firstName: "THILEEPAN", pseudo: "Ramesh maman sami", birthDate: "", age: "", gender: "Homme", idNumber: "", phone: "", van: "", compte: "", incertain: false, notes: "" }
    ];

    const PDF_NAMES_REFERENCE = [
      "APPUTHURAI EP SANTHIRALINGAM ARUNESWARY",
      "ARUMUGAM KUMARASAMY",
      "ARUNASALAM SATHANANTHAN",
      "BALASUNTHARAM NANDAGOPAN",
      "BERGEN MANOHARAN",
      "CHANDRAKANTH GANESARAJAH",
      "CHANDRARUBAN THIRUNAVUKARUSU",
      "DUSHYANTHAN Y",
      "ELLANGOVAN KASINATHAN",
      "EPTHIERARD SYLVIE",
      "GAJAN BASKARAN",
      "GNARATNAM UTHAYAPALAN",
      "GOWRY AKKA",
      "HAYRISHNA JIVAH",
      "ITHURSAN SINTHUJAN",
      "JASOTHA SIVAYOGESWARAN",
      "JEEVANANTHAN SULAXSAN",
      "JIVAH ELLANGOVAN",
      "JUKENTHIRAN SRIRAJAMOORTHY",
      "KAYOORAN SATHIYARASA",
      "KIRTESH JIVAH",
      "KOKULARAM THILLIAMPALAM",
      "KUMARAKULASINGAM SARUJAN",
      "LOGARASA PARTHEEPAN",
      "MAHESWARAN GOWRY",
      "MANIKAM SHANMUGARAJAH",
      "MATHIAPARANAM ITHURSAN",
      "NADARAJAN GOWRISHAN",
      "NAJEEVITH I PUSHPARAJAH",
      "NAMASIVAYAM NANTHAKUMAR",
      "NIVAS ATPUTHARA",
      "PAHHETHARAN JEROME",
      "PALAKUMARU JEAN KANGHATHARAN",
      "PASKARAN VINOTH",
      "PATHMANATHAN PAKEERATHAN",
      "PUSHPARASA RISHIKANTH",
      "RASATHURAI DAYAS",
      "RATNAKUMAR RAJARATNAM",
      "RATNAM EP SIVARAJAH JASOTHA",
      "RAVICHANDRAN ARTHEESAN",
      "ROY SHUBBHRONIL",
      "SABARATNAM KIRUPAKARAN",
      "SANJEEVAN SANTHIRALINGAM KEVIN",
      "SATHANANTHAN VATHANY",
      "SATHURUSINGAM",
      "SELLAIYA MALLIGAVATHY",
      "SETHUKAVALR SENATHIRAJAH",
      "SIVAKUMAR SATHASIVAM",
      "SIVANESAN I THIAGARAJAH",
      "SIVAPARAN THISOKAN",
      "SIVASAMI EP SIVAKUMAR KALAICHCHELVI",
      "SIVASAMY ARUMAINAYAGAM",
      "SIVAYOGESWARAN SINTHUJAN",
      "SRI KANTH I MUTHUKUMARASAMY",
      "SRISANKAR SINNARASA",
      "SUTHARSAN SRIRAJASEKARAN",
      "THARMAGULASINGAM INTHIRANEE KANAGASEKARAM",
      "THIERARD MANICKAM",
      "THIVA",
      "VAKEESAN VIGNSHWARAN",
      "VETTIVELNATHAN KISHANTH",
      "VIJAYARATNAM THILEEPAN"
    ];

    /* ==========================================================================
       2. ÉTAT EN MÉMOIRE + SYNCHRONISATION EN DIRECT SUR LA PAGE WEB
       ========================================================================== */
    const STORAGE_KEY_V3 = "sabarimala_yathirai_data_v3";
    const SYNC_CHANNEL_NAME = "sabarimala_yathirai_live_sync_v1";

    let state = {
      participants: JSON.parse(JSON.stringify(DEFAULT_PARTICIPANTS)),
      accounts: [...DEFAULT_ACCOUNTS],
      vans: [...DEFAULT_VANS]
    };

    let liveChannel = null;
    let isApplyingRemoteSync = false;

    let activeTab = "all"; // 'all' | 'van:Van 1' | ... | 'unassigned' | 'accounts' | 'pdf'

    let filters = {
      search: "",
      status: "all",
      account: "all"
    };

    let pendingDeleteId = null;
    let expandedAccounts = {};

    function calculateAgeFromBirthDate(birthDateStr) {
      if (!birthDateStr) return "";
      const parts = birthDateStr.split("-");
      if (parts.length !== 3) return "";
      const year = Number(parts[0]);
      const month = Number(parts[1]) - 1;
      const day = Number(parts[2]);
      const dob = new Date(year, month, day);
      if (Number.isNaN(dob.getTime())) return "";

      const today = new Date();
      let age = today.getFullYear() - dob.getFullYear();
      const monthDiff = today.getMonth() - dob.getMonth();
      if (monthDiff < 0 || (monthDiff === 0 && today.getDate() < dob.getDate())) {
        age--;
      }
      if (age < 0) return "";
      return `${age} ans`;
    }

    function normalizeParticipant(p) {
      let lastName = p.lastName || "";
      let firstName = p.firstName || "";
      let pseudo = p.pseudo !== undefined ? p.pseudo : (p.surnom || "");
      if (!lastName && !firstName && p.nomComplet) {
        const parts = p.nomComplet.trim().split(/\s+/);
        lastName = parts[0] || "";
        firstName = parts.slice(1).join(" ");
      }
      const birthDate = p.birthDate || "";
      const computedAge = birthDate ? calculateAgeFromBirthDate(birthDate) : "";
      return {
        id: p.id,
        number: p.number,
        lastName,
        firstName,
        pseudo,
        birthDate,
        age: computedAge || p.age || "",
        gender: p.gender || "",
        idNumber: p.idNumber || "",
        phone: p.phone || "",
        van: p.van || "",
        compte: p.compte || "",
        incertain: Boolean(p.incertain),
        notes: p.notes || ""
      };
    }

    function loadStateSafely() {
      try {
        const raw = window.localStorage.getItem(STORAGE_KEY_V3);
        if (raw) {
          applySerializedState(raw);
        }
      } catch (err) {
        const indicator = document.getElementById("storage-indicator");
        if (indicator) indicator.textContent = "Mode mémoire actif";
      }
      initLiveSync();
    }

    function applySerializedState(raw) {
      if (!raw) return false;
      const parsed = typeof raw === "string" ? JSON.parse(raw) : raw;
      if (!parsed || typeof parsed !== "object") return false;

      if (Array.isArray(parsed.vans) && parsed.vans.length > 0) {
        state.vans = parsed.vans;
      }
      if (Array.isArray(parsed.participants) && parsed.participants.length > 0) {
        state.participants = parsed.participants.map(normalizeParticipant);
      }
      if (Array.isArray(parsed.accounts) && parsed.accounts.length > 0) {
        state.accounts = parsed.accounts;
      }
      return true;
    }

    function refreshAllViews() {
      const currentVan = getVanLabelFromTab(activeTab);
      if (currentVan && !state.vans.includes(currentVan)) {
        activeTab = "all";
      }
      renderTabsBar();
      if (activeTab === "accounts") {
        renderAccountsTab();
      } else if (activeTab === "pdf") {
        renderPdfList();
      } else {
        renderParticipantsTable();
      }
      updateAccountFilterDropdown();
      updateCounters();
    }

    function initLiveSync() {
      const indicator = document.getElementById("storage-indicator");

      try {
        if ("BroadcastChannel" in window) {
          liveChannel = new BroadcastChannel(SYNC_CHANNEL_NAME);
          liveChannel.onmessage = function (event) {
            if (!event || !event.data || !event.data.payload) return;
            isApplyingRemoteSync = true;
            try {
              if (applySerializedState(event.data.payload)) {
                try {
                  window.localStorage.setItem(STORAGE_KEY_V3, JSON.stringify(state));
                } catch (e) {}
                refreshAllViews();
                showToast("Page mise à jour en direct");
              }
            } finally {
              isApplyingRemoteSync = false;
            }
          };
        }
      } catch (e) {}

      window.addEventListener("storage", function (e) {
        if (e.key === STORAGE_KEY_V3 && e.newValue) {
          isApplyingRemoteSync = true;
          try {
            if (applySerializedState(e.newValue)) {
              refreshAllViews();
              showToast("Modifications synchronisées sur la page");
            }
          } finally {
            isApplyingRemoteSync = false;
          }
        }
      });

      if (indicator) {
        indicator.textContent = "Page web active • Modifiable par tous";
      }
    }

    function saveStateSafely() {
      const serialized = JSON.stringify({
        vans: state.vans,
        accounts: state.accounts,
        participants: state.participants
      });
      try {
        window.localStorage.setItem(STORAGE_KEY_V3, serialized);
      } catch (err) {}

      if (!isApplyingRemoteSync && liveChannel) {
        try {
          liveChannel.postMessage({
            type: "STATE_UPDATE",
            sentAt: Date.now(),
            payload: serialized
          });
        } catch (err) {}
      }
    }

    function getFullDisplayName(p) {
      return `${p.lastName || ""} ${p.firstName || ""}`.trim();
    }

    /* ==========================================================================
       3. UTILITAIRES D'AFFICHAGE & TOAST
       ========================================================================== */
    function escapeHtml(value) {
      return String(value ?? "")
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;")
        .replace(/'/g, "&#039;");
    }

    function showToast(message) {
      const box = document.getElementById("toast-box");
      if (!box) return;
      const el = document.createElement("div");
      el.className = "toast-msg";
      el.textContent = message;
      box.appendChild(el);
      setTimeout(() => {
        el.style.opacity = "0";
        setTimeout(() => el.remove(), 250);
      }, 2400);
    }

    /* ==========================================================================
       4. NAVIGATION ENTRE LES ONGLETS & AJOUT DYNAMIQUE DE VANS
       ========================================================================== */
    function renderTabsBar() {
      const bar = document.getElementById("main-tabs-bar");
      if (!bar) return;

      const total = state.participants.length;
      const unassignedCount = state.participants.filter(p => !p.van).length;

      let html = `
        <button type="button" class="tab-btn ${activeTab === "all" ? "active" : ""}" onclick="switchTab('all')">
          Tous (<span id="tab-count-all">${total}</span>)
        </button>
      `;

      state.vans.forEach((vanName, idx) => {
        const tabKey = "van:" + vanName;
        const count = state.participants.filter(p => p.van === vanName).length;
        html += `
          <button type="button" class="tab-btn ${activeTab === tabKey ? "active" : ""}" onclick="switchTab('${escapeHtml(tabKey)}')">
            ${escapeHtml(vanName)} (<span id="tab-count-van-${idx}">${count}</span>)
          </button>
        `;
      });

      html += `
        <button type="button" class="tab-btn-add-van" onclick="addNewVan()" title="Ajouter un nouveau Van">
          + Van
        </button>
        <button type="button" class="tab-btn ${activeTab === "unassigned" ? "active" : ""}" onclick="switchTab('unassigned')">
          Non assignés (<span id="tab-count-unassigned">${unassignedCount}</span>)
        </button>
        <button type="button" class="tab-btn ${activeTab === "accounts" ? "active" : ""}" onclick="switchTab('accounts')">
          Comptes (<span id="tab-count-accounts">${state.accounts.length}</span>)
        </button>
        <button type="button" class="tab-btn ${activeTab === "pdf" ? "active" : ""}" onclick="switchTab('pdf')">
          Noms PDF
        </button>
      `;

      bar.innerHTML = html;
    }

    function addNewVan() {
      const nextIndex = state.vans.length + 1;
      let candidate = `Van ${nextIndex}`;
      let counter = nextIndex;
      while (state.vans.includes(candidate)) {
        counter++;
        candidate = `Van ${counter}`;
      }
      state.vans.push(candidate);
      saveStateSafely();
      activeTab = "van:" + candidate;
      renderTabsBar();
      renderParticipantsTable();
      const renameBox = document.getElementById("rename-van-box");
      const renameInput = document.getElementById("rename-van-input");
      if (renameBox && renameInput) {
        renameBox.style.display = "block";
        renameInput.value = candidate;
        renameInput.focus();
        renameInput.select();
      }
      showToast(`${candidate} ajouté — tu peux personnaliser son nom ci-dessus`);
    }

    function toggleRenameVanBox(forceState) {
      const targetVan = getVanLabelFromTab(activeTab);
      if (!targetVan) return;
      const box = document.getElementById("rename-van-box");
      const input = document.getElementById("rename-van-input");
      if (!box || !input) return;

      const shouldShow = typeof forceState === "boolean" ? forceState : box.style.display === "none";
      if (shouldShow) {
        input.value = targetVan;
        box.style.display = "block";
        input.focus();
        input.select();
      } else {
        box.style.display = "none";
      }
    }

    function confirmRenameCurrentVan() {
      const oldVan = getVanLabelFromTab(activeTab);
      const input = document.getElementById("rename-van-input");
      if (!oldVan || !input) return;

      const newVan = input.value.trim();
      if (!newVan || newVan === oldVan) {
        toggleRenameVanBox(false);
        return;
      }

      if (state.vans.some(v => v.toLowerCase() === newVan.toLowerCase() && v !== oldVan)) {
        showToast("Un véhicule porte déjà ce nom");
        return;
      }

      const idx = state.vans.indexOf(oldVan);
      if (idx !== -1) {
        state.vans[idx] = newVan;
      }

      state.participants.forEach(p => {
        if (p.van === oldVan) {
          p.van = newVan;
        }
      });

      activeTab = "van:" + newVan;
      saveStateSafely();
      const box = document.getElementById("rename-van-box");
      if (box) box.style.display = "none";
      renderTabsBar();
      renderParticipantsTable();
      showToast(`"${oldVan}" renommé en "${newVan}"`);
    }

    function switchTab(tabName) {
      activeTab = tabName;
      syncSiteNavHighlight();
      const renameBox = document.getElementById("rename-van-box");
      if (renameBox) renameBox.style.display = "none";
      renderTabsBar();

      const panelParticipants = document.getElementById("panel-participants");
      const panelAccounts = document.getElementById("panel-accounts");
      const panelPdf = document.getElementById("panel-pdf");

      panelParticipants.classList.remove("active");
      panelAccounts.classList.remove("active");
      panelPdf.classList.remove("active");

      if (tabName === "accounts") {
        panelAccounts.classList.add("active");
        renderAccountsTab();
      } else if (tabName === "pdf") {
        panelPdf.classList.add("active");
        renderPdfList();
      } else {
        panelParticipants.classList.add("active");
        renderParticipantsTable();
      }
    }

    function syncSiteNavHighlight() {
      const navParticipants = document.getElementById("site-nav-participants");
      const navAccounts = document.getElementById("site-nav-accounts");
      const navPdf = document.getElementById("site-nav-pdf");
      const navHome = document.getElementById("site-nav-home");

      [navParticipants, navAccounts, navPdf, navHome].forEach(btn => {
        if (btn) btn.classList.remove("active");
      });

      if (activeTab === "accounts" && navAccounts) {
        navAccounts.classList.add("active");
      } else if (activeTab === "pdf" && navPdf) {
        navPdf.classList.add("active");
      } else if (navParticipants) {
        navParticipants.classList.add("active");
      }
    }

    function scrollToSiteSection(sectionId) {
      const el = document.getElementById(sectionId);
      if (el) {
        el.scrollIntoView({ behavior: "smooth", block: "start" });
      }
    }

    function getPublicSiteUrl() {
      try {
        const href = window.location && window.location.href ? window.location.href : "";
        if (href && (href.startsWith("http://") || href.startsWith("https://"))) {
          return href;
        }
      } catch (e) {}
      return "https://parisayyapankovil-ux.github.io/yathirai-sabarimala.html/";
    }

    function refreshSiteUrlBadge() {
      const el = document.getElementById("site-url-display");
      if (!el) return;
      const url = getPublicSiteUrl();
      el.textContent = url;
      el.title = url;
    }

    function copySiteLink() {
      const url = getPublicSiteUrl();
      copyTextFallback(url);
      showToast("Lien du site copié !");
    }

    /* ==========================================================================
       5. COMPTEURS & SYNCHRONISATION DES LISTES DÉROULANTES
       ========================================================================== */
    function updateCounters() {
      const total = state.participants.length;
      const confirmed = state.participants.filter(p => !p.incertain).length;
      const uncertain = state.participants.filter(p => p.incertain).length;
      const completed = state.participants.filter(p => getFullDisplayName(p) !== "").length;

      const setText = (id, val) => {
        const el = document.getElementById(id);
        if (el) el.textContent = val;
      };

      setText("stat-total", total);
      setText("stat-confirmed", confirmed);
      setText("stat-uncertain", uncertain);
      setText("stat-completed", completed);

      setText("tab-count-all", total);
      state.vans.forEach((vanName, idx) => {
        setText(`tab-count-van-${idx}`, state.participants.filter(p => p.van === vanName).length);
      });
      setText("tab-count-unassigned", state.participants.filter(p => !p.van).length);
      setText("tab-count-accounts", state.accounts.length);
    }

    function buildVanSelectOptions(selectedVan) {
      const val = (selectedVan || "").trim();
      let html = `<option value="" ${val === "" ? "selected" : ""}>Non assigné</option>`;
      state.vans.forEach(vanName => {
        html += `<option value="${escapeHtml(vanName)}" ${val === vanName ? "selected" : ""}>${escapeHtml(vanName)}</option>`;
      });
      if (val !== "" && !state.vans.includes(val)) {
        html += `<option value="${escapeHtml(val)}" selected>${escapeHtml(val)}</option>`;
      }
      return html;
    }

    function buildAccountSelectOptions(selectedValue) {
      const val = (selectedValue || "").trim();
      let html = `<option value="" ${val === "" ? "selected" : ""}>À vérifier</option>`;
      html += `<option value="Pas inscrit" ${val === "Pas inscrit" ? "selected" : ""}>Pas inscrit</option>`;
      html += `<optgroup label="Comptes d'enregistrement (${state.accounts.length})">`;
      state.accounts.forEach(acc => {
        html += `<option value="${escapeHtml(acc)}" ${val === acc ? "selected" : ""}>${escapeHtml(acc)}</option>`;
      });
      html += `</optgroup>`;

      if (val !== "" && val !== "Pas inscrit" && !state.accounts.includes(val)) {
        html += `<option value="${escapeHtml(val)}" selected>${escapeHtml(val)}</option>`;
      }
      return html;
    }

    function updateAccountFilterDropdown() {
      const select = document.getElementById("account-filter");
      if (!select) return;
      const current = filters.account;

      let html = `<option value="all">Tous les comptes (${state.participants.length})</option>`;
      html += `<option value="">À vérifier (${state.participants.filter(p => !p.compte).length})</option>`;
      html += `<option value="Pas inscrit">Pas inscrit (${state.participants.filter(p => p.compte === "Pas inscrit").length})</option>`;
      html += `<optgroup label="Comptes d'enregistrement">`;
      state.accounts.forEach(acc => {
        const count = state.participants.filter(p => p.compte === acc).length;
        html += `<option value="${escapeHtml(acc)}">${escapeHtml(acc)} (${count})</option>`;
      });
      html += `</optgroup>`;

      select.innerHTML = html;
      select.value = current;
    }

    /* ==========================================================================
       6. RENDU ET ÉDITION DIRECTE DU TABLEAU DES PARTICIPANTS & VANS
       ========================================================================== */
    function getVanLabelFromTab(tab) {
      if (tab && tab.startsWith("van:")) {
        return tab.slice(4);
      }
      return null;
    }

    function getFilteredParticipants() {
      const q = filters.search.trim().toLowerCase();
      const targetVan = getVanLabelFromTab(activeTab);

      return state.participants
        .slice()
        .sort((a, b) => a.number - b.number)
        .filter(p => {
          if (targetVan && p.van !== targetVan) return false;
          if (activeTab === "unassigned" && (p.van || "") !== "") return false;

          if (filters.status === "confirmed" && p.incertain) return false;
          if (filters.status === "uncertain" && !p.incertain) return false;
          if (filters.status === "unregistered" && p.compte !== "Pas inscrit") return false;
          if (filters.status === "hasnotes" && !(p.notes || "").trim()) return false;

          if (filters.account !== "all") {
            if ((p.compte || "") !== filters.account) return false;
          }

          if (!q) return true;
          const hay = `${p.number} ${p.lastName} ${p.firstName} ${p.pseudo} ${p.age} ${p.gender} ${p.idNumber} ${p.phone} ${p.van} ${p.compte} ${p.notes}`.toLowerCase();
          return hay.includes(q);
        });
    }

    function getVanSelectClass(van) {
      const idx = state.vans.indexOf(van);
      if (idx === 0) return "inline-select van-select-badge v1";
      if (idx === 1) return "inline-select van-select-badge v2";
      if (idx === 2) return "inline-select van-select-badge v3";
      if (idx === 3) return "inline-select van-select-badge v4";
      if (idx >= 4) return "inline-select van-select-badge v5";
      return "inline-select";
    }

    function renderParticipantsTable() {
      updateCounters();
      updateAccountFilterDropdown();

      const tbody = document.getElementById("participants-tbody");
      const emptyBox = document.getElementById("participants-empty");
      const vanBanner = document.getElementById("van-context-banner");
      const list = getFilteredParticipants();

      const targetVan = getVanLabelFromTab(activeTab);
      if (targetVan) {
        const vanMembers = state.participants.filter(p => p.van === targetVan);
        const vanConfirmed = vanMembers.filter(p => !p.incertain).length;
        const vanUncertain = vanMembers.filter(p => p.incertain).length;
        vanBanner.style.display = "flex";
        document.getElementById("van-banner-title").textContent = `🚐 Répartition — ${targetVan}`;
        document.getElementById("van-banner-sub").textContent =
          `${vanMembers.length} passager${vanMembers.length > 1 ? "s" : ""} (${vanConfirmed} confirmé${vanConfirmed > 1 ? "s" : ""}, ${vanUncertain} incertain${vanUncertain > 1 ? "s" : ""})`;
      } else {
        vanBanner.style.display = "none";
      }

      if (list.length === 0) {
        tbody.innerHTML = "";
        emptyBox.style.display = "block";
        return;
      }

      emptyBox.style.display = "none";

      tbody.innerHTML = list.map(p => {
        let selectClass = "inline-select";
        if (p.compte === "Pas inscrit") {
          selectClass += " status-unreg";
        } else if (p.compte && p.compte.trim() !== "") {
          selectClass += " status-assigned";
        }

        const fullName = getFullDisplayName(p);
        const displayTitle = fullName || p.pseudo || `Participant #${p.number}`;
        const isConfirmingDel = pendingDeleteId === p.id;

        const infoBadges = [];
        if (p.age) infoBadges.push(`<span class="meta-mini-badge">${escapeHtml(p.age)}</span>`);
        if (p.gender) infoBadges.push(`<span class="meta-mini-badge">${escapeHtml(p.gender)}</span>`);
        if (p.idNumber) infoBadges.push(`<span class="meta-mini-badge">ID: ${escapeHtml(p.idNumber)}</span>`);
        if (p.phone) infoBadges.push(`<span class="meta-mini-badge">📞 ${escapeHtml(p.phone)}</span>`);

        return `
          <tr>
            <td class="cell-num">${p.number}</td>
            <td>
              <div class="person-cell-trigger" onclick="openPersonModal(${p.id})" title="Cliquer pour modifier la fiche ou ajouter une note">
                <div class="person-fullname ${fullName ? "" : "missing"}">
                  ${escapeHtml(displayTitle)}
                </div>
                <div class="person-pseudo-row">
                  ${p.pseudo ? `<span class="pseudo-badge">@${escapeHtml(p.pseudo)}</span>` : ""}
                </div>
                ${p.notes ? `<div class="note-preview">📝 ${escapeHtml(p.notes)}</div>` : ""}
              </div>
            </td>
            <td>
              <div style="display: flex; flex-wrap: wrap; gap: 4px; cursor: pointer;" onclick="openPersonModal(${p.id})">
                ${infoBadges.length > 0 ? infoBadges.join("") : `<span style="font-size: 0.78rem; color: var(--text-light);">+ Ajouter infos</span>`}
              </div>
            </td>
            <td>
              <select class="${getVanSelectClass(p.van)}"
                onchange="updateParticipantField(${p.id}, 'van', this.value)">
                ${buildVanSelectOptions(p.van)}
              </select>
            </td>
            <td>
              <select class="${selectClass}"
                onchange="updateParticipantField(${p.id}, 'compte', this.value)">
                ${buildAccountSelectOptions(p.compte)}
              </select>
            </td>
            <td style="text-align: center;">
              <button type="button"
                class="status-toggle ${p.incertain ? 'uncertain' : 'confirmed'}"
                onclick="toggleParticipantStatus(${p.id})">
                ${p.incertain ? 'Incertain (!)' : 'Confirmé'}
              </button>
            </td>
            <td style="text-align: right; white-space: nowrap;">
              <button type="button" class="btn btn-outline" style="padding: 6px 10px; font-size: 0.78rem;"
                onclick="openPersonModal(${p.id})">
                Modifier / Notes
              </button>
              <button type="button"
                class="btn-del-row ${isConfirmingDel ? 'confirming' : ''}"
                onclick="handleDeleteParticipant(${p.id})">
                ${isConfirmingDel ? '?' : '✕'}
              </button>
            </td>
          </tr>
        `;
      }).join("");
    }

    function updateParticipantField(id, field, value) {
      const person = state.participants.find(p => p.id === id);
      if (!person) return;
      person[field] = value.trim();
      saveStateSafely();
      renderParticipantsTable();
      showToast("Modification enregistrée");
    }

    function toggleParticipantStatus(id) {
      const person = state.participants.find(p => p.id === id);
      if (!person) return;
      person.incertain = !person.incertain;
      saveStateSafely();
      renderParticipantsTable();
      const label = getFullDisplayName(person) || person.pseudo || "Participant";
      showToast(`${label} : ${person.incertain ? "Incertain (!)" : "Confirmé"}`);
    }

    function handleDeleteParticipant(id) {
      if (pendingDeleteId !== id) {
        pendingDeleteId = id;
        renderParticipantsTable();
        setTimeout(() => {
          if (pendingDeleteId === id) {
            pendingDeleteId = null;
            renderParticipantsTable();
          }
        }, 3500);
        return;
      }

      const target = state.participants.find(p => p.id === id);
      state.participants = state.participants.filter(p => p.id !== id);
      pendingDeleteId = null;
      saveStateSafely();
      renderParticipantsTable();
      if (target) showToast(`${getFullDisplayName(target) || target.pseudo || "Participant"} supprimé`);
    }

    function addParticipant() {
      const maxNum = state.participants.reduce((max, p) => Math.max(max, p.number), 0);
      const maxId = state.participants.reduce((max, p) => Math.max(max, p.id), 0);
      const defaultVan = getVanLabelFromTab(activeTab) || "";
      const newPerson = {
        id: maxId + 1,
        number: maxNum + 1,
        lastName: "",
        firstName: "",
        pseudo: `Nouveau #${maxNum + 1}`,
        age: "",
        gender: "",
        idNumber: "",
        phone: "",
        van: defaultVan,
        compte: "",
        incertain: false,
        notes: ""
      };
      state.participants.push(newPerson);
      saveStateSafely();
      renderParticipantsTable();
      openPersonModal(newPerson.id);
    }

    /* ==========================================================================
       6B. MODALE DE FICHE COMPLÈTE & NOTES
       ========================================================================== */
    function openPersonModal(id) {
      const person = state.participants.find(p => p.id === id);
      if (!person) return;

      document.getElementById("modal-person-title").textContent =
        `Fiche #${person.number} — ${getFullDisplayName(person) || person.pseudo || "Participant"}`;

      document.getElementById("edit-id").value = person.id;
      document.getElementById("edit-lastname").value = person.lastName || "";
      document.getElementById("edit-firstname").value = person.firstName || "";
      document.getElementById("edit-pseudo").value = person.pseudo || "";
      document.getElementById("edit-van").innerHTML = buildVanSelectOptions(person.van || "");
      document.getElementById("edit-van").value = person.van || "";
      document.getElementById("edit-birthdate").value = person.birthDate || "";
      document.getElementById("edit-age").value = person.birthDate ? calculateAgeFromBirthDate(person.birthDate) : (person.age || "");
      document.getElementById("edit-gender").value = person.gender || "";
      document.getElementById("edit-idnumber").value = person.idNumber || "";
      document.getElementById("edit-phone").value = person.phone || "";
      document.getElementById("edit-status").value = person.incertain ? "uncertain" : "confirmed";
      document.getElementById("edit-notes").value = person.notes || "";

      const accSelect = document.getElementById("edit-account");
      accSelect.innerHTML = buildAccountSelectOptions(person.compte) +
        `<option value="__custom__">+ Saisie libre d'un autre compte...</option>`;

      const customWrap = document.getElementById("edit-custom-account-wrap");
      const customInput = document.getElementById("edit-custom-account");
      customWrap.style.display = "none";
      customInput.value = "";
      accSelect.value = person.compte || "";

      document.getElementById("person-modal").classList.add("open");
    }

    function onBirthdateChange() {
      const dobVal = document.getElementById("edit-birthdate").value;
      const computed = calculateAgeFromBirthDate(dobVal);
      if (computed) {
        document.getElementById("edit-age").value = computed;
      }
    }

    function onModalAccountSelect(val) {
      const customWrap = document.getElementById("edit-custom-account-wrap");
      if (val === "__custom__") {
        customWrap.style.display = "flex";
        document.getElementById("edit-custom-account").focus();
      } else {
        customWrap.style.display = "none";
      }
    }

    function closePersonModal() {
      document.getElementById("person-modal").classList.remove("open");
    }

    function savePersonModal() {
      const id = Number(document.getElementById("edit-id").value);
      const person = state.participants.find(p => p.id === id);
      if (!person) return;

      person.lastName = document.getElementById("edit-lastname").value.trim();
      person.firstName = document.getElementById("edit-firstname").value.trim();
      person.pseudo = document.getElementById("edit-pseudo").value.trim();
      person.van = document.getElementById("edit-van").value;
      person.birthDate = document.getElementById("edit-birthdate").value;
      const autoAge = person.birthDate ? calculateAgeFromBirthDate(person.birthDate) : "";
      person.age = autoAge || document.getElementById("edit-age").value.trim();
      person.gender = document.getElementById("edit-gender").value;
      person.idNumber = document.getElementById("edit-idnumber").value.trim();
      person.phone = document.getElementById("edit-phone").value.trim();
      person.incertain = document.getElementById("edit-status").value === "uncertain";
      person.notes = document.getElementById("edit-notes").value.trim();

      const selectedAcc = document.getElementById("edit-account").value;
      if (selectedAcc === "__custom__") {
        person.compte = document.getElementById("edit-custom-account").value.trim();
      } else {
        person.compte = selectedAcc;
      }

      saveStateSafely();
      closePersonModal();
      renderParticipantsTable();
      showToast(`Fiche de ${getFullDisplayName(person) || person.pseudo} enregistrée`);
    }

    /* ==========================================================================
       7. GESTION DES COMPTES D'ENREGISTREMENT (ONGLET COMPTES)
       ========================================================================== */
    function toggleAccountMembersPanel(index) {
      const acc = state.accounts[index];
      if (!acc) return;
      expandedAccounts[acc] = !expandedAccounts[acc];
      renderAccountsTab();
    }

    function assignPersonToAccountFromTab(personId, newAccountName, currentAccountName) {
      const person = state.participants.find(p => p.id === personId);
      if (!person) return;
      person.compte = newAccountName;
      if (currentAccountName) {
        expandedAccounts[currentAccountName] = true;
      }
      if (newAccountName) {
        expandedAccounts[newAccountName] = true;
      }
      saveStateSafely();
      renderParticipantsTable();
      renderAccountsTab();
      showToast(`Compte mis à jour pour ${getFullDisplayName(person) || person.pseudo}`);
    }

    function assignPersonVanFromAccountTab(personId, newVan, accountName) {
      const person = state.participants.find(p => p.id === personId);
      if (!person) return;
      person.van = newVan;
      if (accountName) {
        expandedAccounts[accountName] = true;
      }
      saveStateSafely();
      renderParticipantsTable();
      renderAccountsTab();
      showToast(`${getFullDisplayName(person) || person.pseudo} affecté à ${newVan || "Non assigné"}`);
    }

    function togglePersonStatusFromAccountTab(personId, accountName) {
      const person = state.participants.find(p => p.id === personId);
      if (!person) return;
      person.incertain = !person.incertain;
      if (accountName) {
        expandedAccounts[accountName] = true;
      }
      saveStateSafely();
      renderParticipantsTable();
      renderAccountsTab();
      showToast(`${getFullDisplayName(person) || person.pseudo} : ${person.incertain ? "Incertain (!)" : "Confirmé"}`);
    }

    function renderAccountsTab() {
      updateCounters();
      const container = document.getElementById("accounts-list");
      if (!container) return;

      if (state.accounts.length === 0) {
        container.innerHTML = `<div class="empty-msg">Aucun compte enregistré. Ajoute un compte ci-dessus.</div>`;
        return;
      }

      const availableForAttach = state.participants
        .slice()
        .sort((a, b) => a.number - b.number);

      container.innerHTML = state.accounts.map((acc, idx) => {
        const linkedMembers = state.participants
          .filter(p => p.compte === acc)
          .sort((a, b) => a.number - b.number);
        const linkedCount = linkedMembers.length;
        const isExpanded = Boolean(expandedAccounts[acc]);

        const membersRowsHtml = linkedMembers.length > 0
          ? linkedMembers.map(p => {
              const fullName = getFullDisplayName(p);
              const title = fullName || p.pseudo || `Participant #${p.number}`;
              return `
                <tr>
                  <td class="cell-num">${p.number}</td>
                  <td>
                    <div class="person-cell-trigger" onclick="openPersonModal(${p.id})">
                      <div class="person-fullname ${fullName ? "" : "missing"}">${escapeHtml(title)}</div>
                      ${p.pseudo ? `<div class="person-pseudo-row"><span class="pseudo-badge">@${escapeHtml(p.pseudo)}</span></div>` : ""}
                    </div>
                  </td>
                  <td>
                    <select class="${getVanSelectClass(p.van)}"
                      onchange="assignPersonVanFromAccountTabByIndex(${p.id}, this.value, ${idx})">
                      ${buildVanSelectOptions(p.van)}
                    </select>
                  </td>
                  <td>
                    <select class="inline-select"
                      onchange="assignPersonToAccountFromTabByIndex(${p.id}, this.value, ${idx})">
                      ${buildAccountSelectOptions(p.compte)}
                    </select>
                  </td>
                  <td style="text-align: center;">
                    <button type="button"
                      class="status-toggle ${p.incertain ? 'uncertain' : 'confirmed'}"
                      onclick="togglePersonStatusFromAccountTabByIndex(${p.id}, ${idx})">
                      ${p.incertain ? 'Incertain (!)' : 'Confirmé'}
                    </button>
                  </td>
                  <td style="text-align: right;">
                    <button type="button" class="btn btn-outline" style="padding: 6px 10px; font-size: 0.78rem;"
                      onclick="openPersonModal(${p.id})">
                      Modifier / Fiche
                    </button>
                  </td>
                </tr>
              `;
            }).join("")
          : `
            <tr>
              <td colspan="6" style="text-align: center; padding: 16px; color: var(--text-muted); font-size: 0.85rem;">
                Aucune personne rattachée à ce compte pour l'instant. Utilise le sélecteur ci-dessus pour en affecter une.
              </td>
            </tr>
          `;

        const attachOptionsHtml = availableForAttach
          .filter(p => p.compte !== acc)
          .map(p => {
            const label = `#${p.number} — ${getFullDisplayName(p) || p.pseudo}${p.compte ? ` (${p.compte})` : ""}`;
            return `<option value="${p.id}">${escapeHtml(label)}</option>`;
          }).join("");

        return `
          <div style="border: 1px solid var(--border-color); border-radius: 12px; margin-bottom: 12px; background: #fafaf9; overflow: hidden;">
            <div class="account-item" style="margin-bottom: 0; border: none; border-radius: 0; background: transparent;">
              <span class="account-index">${idx + 1}</span>
              <input type="text" class="account-name-input"
                value="${escapeHtml(acc)}"
                onchange="renameAccount(${idx}, this.value)" />
              <button type="button" class="badge-count"
                title="Afficher ou masquer la liste des personnes de ce compte"
                onclick="toggleAccountMembersPanel(${idx})">
                ${linkedCount} personne${linkedCount > 1 ? "s" : ""} ${isExpanded ? "▲" : "▼"}
              </button>
              <button type="button" class="btn btn-outline" style="padding: 6px 10px; font-size: 0.78rem;"
                onclick="toggleAccountMembersPanel(${idx})">
                ${isExpanded ? "Fermer" : "Personnes / Van"}
              </button>
              <button type="button" class="btn-del-row"
                onclick="deleteAccount(${idx})">
                Supprimer
              </button>
            </div>

            <div style="display: ${isExpanded ? "block" : "none"}; padding: 12px 14px 14px; border-top: 1px solid var(--border-color); background: #ffffff;">
              <div style="display: flex; flex-wrap: wrap; align-items: center; justify-content: space-between; gap: 10px; margin-bottom: 10px;">
                <strong style="font-size: 0.86rem;">Personnes sur ce compte (${linkedCount})</strong>
                <div class="btn-group">
                  <select id="attach-person-select-${idx}" class="inline-select" style="width: auto; min-width: 240px;">
                    <option value="">+ Affecter une personne à ce compte...</option>
                    ${attachOptionsHtml}
                  </select>
                  <button type="button" class="btn btn-saffron" style="padding: 7px 12px; font-size: 0.8rem;"
                    onclick="attachSelectedPersonToAccount(${idx})">
                    Affecter
                  </button>
                </div>
              </div>

              <div class="table-responsive">
                <table style="min-width: 680px;">
                  <thead>
                    <tr>
                      <th style="width: 48px; text-align: center;">#</th>
                      <th>Personne (clic = fiche)</th>
                      <th style="width: 165px;">Van</th>
                      <th style="width: 195px;">Compte</th>
                      <th style="width: 118px; text-align: center;">Statut</th>
                      <th style="width: 125px; text-align: right;">Fiche</th>
                    </tr>
                  </thead>
                  <tbody>
                    ${membersRowsHtml}
                  </tbody>
                </table>
              </div>
            </div>
          </div>
        `;
      }).join("");
    }

    function attachSelectedPersonToAccount(accountIndex) {
      const accName = state.accounts[accountIndex];
      const sel = document.getElementById(`attach-person-select-${accountIndex}`);
      if (!accName || !sel || !sel.value) return;
      assignPersonToAccountFromTab(Number(sel.value), accName, accName);
    }

    function assignPersonToAccountFromTabByIndex(personId, newAccountName, accountIndex) {
      const currentAcc = state.accounts[accountIndex] || "";
      assignPersonToAccountFromTab(personId, newAccountName, currentAcc);
    }

    function assignPersonVanFromAccountTabByIndex(personId, newVan, accountIndex) {
      const currentAcc = state.accounts[accountIndex] || "";
      assignPersonVanFromAccountTab(personId, newVan, currentAcc);
    }

    function togglePersonStatusFromAccountTabByIndex(personId, accountIndex) {
      const currentAcc = state.accounts[accountIndex] || "";
      togglePersonStatusFromAccountTab(personId, currentAcc);
    }

    function addAccount() {
      const input = document.getElementById("new-account-input");
      if (!input) return;
      const val = input.value.trim();
      if (!val) {
        showToast("Saisis un nom de compte avant d'ajouter");
        input.focus();
        return;
      }
      if (state.accounts.some(acc => acc.toLowerCase() === val.toLowerCase())) {
        showToast("Ce compte existe déjà dans la liste");
        return;
      }

      state.accounts.push(val);
      expandedAccounts[val] = true;
      input.value = "";
      saveStateSafely();
      renderAccountsTab();
      updateAccountFilterDropdown();
      showToast(`Compte "${val}" ajouté`);
    }

    function renameAccount(index, newName) {
      const trimmed = (newName || "").trim();
      const oldName = state.accounts[index];
      if (!trimmed || trimmed === oldName) {
        renderAccountsTab();
        return;
      }

      const wasExpanded = Boolean(expandedAccounts[oldName]);
      if (wasExpanded) {
        delete expandedAccounts[oldName];
        expandedAccounts[trimmed] = true;
      }

      state.accounts[index] = trimmed;
      state.participants.forEach(p => {
        if (p.compte === oldName) {
          p.compte = trimmed;
        }
      });

      if (filters.account === oldName) {
        filters.account = trimmed;
      }

      saveStateSafely();
      renderAccountsTab();
      updateAccountFilterDropdown();
      showToast(`Compte renommé en "${trimmed}"`);
    }

    function deleteAccount(index) {
      const removed = state.accounts[index];
      state.accounts.splice(index, 1);

      state.participants.forEach(p => {
        if (p.compte === removed) {
          p.compte = "";
        }
      });

      if (filters.account === removed) {
        filters.account = "all";
      }

      saveStateSafely();
      renderAccountsTab();
      updateAccountFilterDropdown();
      showToast(`Compte "${removed}" supprimé`);
    }

    /* ==========================================================================
       8. ONGLET 3 : NOMS DU PDF (RÉFÉRENCE & COPIE RAPIDE)
       ========================================================================== */
    function renderPdfList() {
      const grid = document.getElementById("pdf-list-grid");
      const searchEl = document.getElementById("pdf-search-input");
      const q = (searchEl ? searchEl.value : "").trim().toLowerCase();

      const filtered = PDF_NAMES_REFERENCE.filter(name => name.toLowerCase().includes(q));

      if (filtered.length === 0) {
        grid.innerHTML = `<div class="empty-msg" style="grid-column: 1 / -1;">Aucun nom trouvé.</div>`;
        return;
      }

      grid.innerHTML = filtered.map((name, idx) => `
        <div class="pdf-item">
          <span>${escapeHtml(name)}</span>
          <button type="button" class="btn btn-outline" style="padding: 5px 10px; font-size: 0.78rem;"
            onclick="copyPdfName(${idx}, '${escapeHtml(q)}')">
            Copier
          </button>
        </div>
      `).join("");
    }

    function copyPdfName(filteredIndex, query) {
      const filtered = PDF_NAMES_REFERENCE.filter(name => name.toLowerCase().includes(query));
      const text = filtered[filteredIndex];
      if (!text) return;
      copyTextFallback(text);
      showToast(`Copié : ${text}`);
    }

    /* ==========================================================================
       9. FILTRES, EXPORTS (WHATSAPP / CSV) & RÉINITIALISATION
       ========================================================================== */
    function onSearchChange(val) {
      filters.search = val;
      renderParticipantsTable();
    }

    function setStatusFilter(status, btnEl) {
      filters.status = status;
      document.querySelectorAll(".pill-btn").forEach(b => b.classList.remove("active"));
      if (btnEl) btnEl.classList.add("active");
      renderParticipantsTable();
    }

    function onAccountFilterChange(val) {
      filters.account = val;
      renderParticipantsTable();
    }

    function copyTextFallback(text) {
      const ta = document.createElement("textarea");
      ta.value = text;
      ta.style.position = "fixed";
      ta.style.opacity = "0";
      document.body.appendChild(ta);
      ta.select();
      try {
        document.execCommand("copy");
      } catch (e) {}
      document.body.removeChild(ta);
    }

    function copyForWhatsApp() {
      const sorted = state.participants.slice().sort((a, b) => a.number - b.number);
      const confirmedCount = sorted.filter(p => !p.incertain).length;
      const uncertainCount = sorted.filter(p => p.incertain).length;

      const lines = [
        `*🕉️ YATHIRAI SABARIMALA — LISTE DES PARTICIPANTS (${sorted.length})*`,
        `✅ Confirmés : ${confirmedCount} | ❗ Incertains : ${uncertainCount}`,
        `--------------------------------`
      ];

      sorted.forEach(p => {
        const mark = p.incertain ? " ❗" : "";
        const fullName = getFullDisplayName(p);
        const mainName = fullName || p.pseudo;
        const pseudoPart = fullName && p.pseudo ? ` (@${p.pseudo})` : "";
        const vanPart = p.van ? ` • 🚐 ${p.van}` : "";
        const accPart = p.compte ? ` [${p.compte}]` : "";
        lines.push(`${p.number}. *${mainName}*${pseudoPart}${mark}${vanPart}${accPart}`);
      });

      copyTextFallback(lines.join("\n"));
      showToast("Liste complète copiée pour WhatsApp !");
    }

    function buildWhatsAppShareText() {
      const sorted = state.participants.slice().sort((a, b) => a.number - b.number);
      const confirmedCount = sorted.filter(p => !p.incertain).length;
      const uncertainCount = sorted.filter(p => p.incertain).length;
      const pageUrl = getPublicSiteUrl();

      const lines = [
        `*🕉️ YATHIRAI SABARIMALA (${sorted.length} participants)*`,
        `✅ Confirmés : ${confirmedCount} | ❗ Incertains : ${uncertainCount}`,
        `🚐 Vans : ${state.vans.join(", ") || "Aucun"}`,
        `🌐 Ouvrir la page web : ${pageUrl}`,
        `--------------------------------`
      ];

      sorted.forEach(p => {
        const mark = p.incertain ? " ❗" : "";
        const fullName = getFullDisplayName(p);
        const mainName = fullName || p.pseudo;
        const pseudoPart = fullName && p.pseudo ? ` (@${p.pseudo})` : "";
        const vanPart = p.van ? ` • 🚐 ${p.van}` : "";
        lines.push(`${p.number}. *${mainName}*${pseudoPart}${mark}${vanPart}`);
      });

      return lines.join("\n");
    }

    function openWhatsAppShare() {
      const text = buildWhatsAppShareText();
      copyTextFallback(text);
      const encoded = encodeURIComponent(text);
      const waUrl = encoded.length <= 3500
        ? `https://wa.me/?text=${encoded}`
        : "https://wa.me/";
      try {
        window.open(waUrl, "_blank", "noopener,noreferrer");
        showToast("WhatsApp ouvert (texte aussi copié dans le presse-papiers)");
      } catch (e) {
        showToast("Texte copié — colle-le directement dans WhatsApp");
      }
    }

    function copyCurrentVanWhatsApp() {
      const targetVan = getVanLabelFromTab(activeTab);
      if (!targetVan) return;

      const members = state.participants
        .filter(p => p.van === targetVan)
        .sort((a, b) => a.number - b.number);

      const lines = [
        `*🚐 YATHIRAI SABARIMALA — ${targetVan.toUpperCase()} (${members.length} passagers)*`,
        `--------------------------------`
      ];

      members.forEach((p, index) => {
        const mark = p.incertain ? " ❗" : "";
        const fullName = getFullDisplayName(p);
        const mainName = fullName || p.pseudo;
        const pseudoPart = fullName && p.pseudo ? ` (@${p.pseudo})` : "";
        const idPart = p.idNumber ? ` | ID: ${p.idNumber}` : "";
        const phonePart = p.phone ? ` | 📞 ${p.phone}` : "";
        lines.push(`${index + 1}. *${mainName}*${pseudoPart}${mark}${idPart}${phonePart}`);
      });

      copyTextFallback(lines.join("\n"));
      showToast(`Liste du ${targetVan} copiée pour WhatsApp !`);
    }

    function exportCSV() {
      const sorted = state.participants.slice().sort((a, b) => a.number - b.number);
      const header = ["Numéro", "Nom", "Prénom", "Pseudo / Repère", "Date de naissance", "Âge", "Genre", "N° ID", "Téléphone", "Van", "Compte d'enregistrement", "Statut", "Notes"];
      const rows = sorted.map(p => [
        p.number,
        `"${(p.lastName || "").replace(/"/g, '""')}"`,
        `"${(p.firstName || "").replace(/"/g, '""')}"`,
        `"${(p.pseudo || "").replace(/"/g, '""')}"`,
        `"${(p.birthDate || "").replace(/"/g, '""')}"`,
        `"${(p.age || "").replace(/"/g, '""')}"`,
        `"${(p.gender || "").replace(/"/g, '""')}"`,
        `"${(p.idNumber || "").replace(/"/g, '""')}"`,
        `"${(p.phone || "").replace(/"/g, '""')}"`,
        `"${(p.van || "Non assigné").replace(/"/g, '""')}"`,
        `"${(p.compte || "À vérifier").replace(/"/g, '""')}"`,
        p.incertain ? "Incertain (!)" : "Confirmé",
        `"${(p.notes || "").replace(/"/g, '""')}"`
      ].join(";"));

      const csv = "\uFEFF" + [header.join(";"), ...rows].join("\n");
      const blob = new Blob([csv], { type: "text/csv;charset=utf-8;" });
      const url = URL.createObjectURL(blob);
      const a = document.createElement("a");
      a.href = url;
      a.download = "yathirai-sabarimala-vans.csv";
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      URL.revokeObjectURL(url);
      showToast("Fichier CSV complet téléchargé !");
    }

    function exportBackupJSON() {
      const payload = JSON.stringify({
        exportedAt: new Date().toISOString(),
        vans: state.vans,
        accounts: state.accounts,
        participants: state.participants
      }, null, 2);

      const blob = new Blob([payload], { type: "application/json;charset=utf-8;" });
      const url = URL.createObjectURL(blob);
      const a = document.createElement("a");
      a.href = url;
      a.download = "sauvegarde-yathirai-sabarimala.json";
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      URL.revokeObjectURL(url);
      showToast("Sauvegarde JSON téléchargée !");
    }

    function triggerImportJSON() {
      const input = document.getElementById("import-json-input");
      if (input) {
        input.value = "";
        input.click();
      }
    }

    function importBackupJSON(event) {
      const file = event && event.target && event.target.files && event.target.files[0];
      if (!file) return;

      const reader = new FileReader();
      reader.onload = function (e) {
        try {
          const data = JSON.parse(e.target.result);
          if (Array.isArray(data.vans) && data.vans.length > 0) {
            state.vans = data.vans;
          }
          if (Array.isArray(data.accounts) && data.accounts.length > 0) {
            state.accounts = data.accounts;
          }
          if (Array.isArray(data.participants) && data.participants.length > 0) {
            state.participants = data.participants.map(normalizeParticipant);
          }
          saveStateSafely();
          activeTab = "all";
          renderTabsBar();
          renderParticipantsTable();
          renderAccountsTab();
          showToast("Sauvegarde JSON restaurée avec succès !");
        } catch (err) {
          showToast("Fichier JSON invalide");
        }
      };
      reader.readAsText(file);
    }

    function toggleResetConfirm(show) {
      const banner = document.getElementById("reset-banner");
      if (banner) banner.classList.toggle("visible", show);
    }

    function resetAllData() {
      state.participants = JSON.parse(JSON.stringify(DEFAULT_PARTICIPANTS));
      state.accounts = [...DEFAULT_ACCOUNTS];
      state.vans = [...DEFAULT_VANS];
      filters = { search: "", status: "all", account: "all" };
      document.getElementById("search-input").value = "";
      document.querySelectorAll(".pill-btn").forEach(b => {
        b.classList.toggle("active", b.dataset.status === "all");
      });
      saveStateSafely();
      toggleResetConfirm(false);
      switchTab("all");
      renderAccountsTab();
      showToast("Données initiales restaurées (54 participants, 16 comptes & 4 vans)");
    }

    /* ==========================================================================
       10. INITIALISATION IMMÉDIATE AU CHARGEMENT
       ========================================================================== */
    function toggleAddMenu(event) {
      if (event) event.stopPropagation();
      const dropdown = document.getElementById("add-menu-dropdown");
      if (!dropdown) return;
      dropdown.classList.toggle("open");
    }

    function closeAddMenu() {
      const dropdown = document.getElementById("add-menu-dropdown");
      if (dropdown) dropdown.classList.remove("open");
    }

    function chooseAddOption(type) {
      closeAddMenu();
      if (type === "person") {
        switchTab("all");
        addParticipant();
      } else if (type === "van") {
        switchTab("all");
        addNewVan();
      } else if (type === "account") {
        switchTab("accounts");
        setTimeout(() => {
          const accInput = document.getElementById("new-account-input");
          if (accInput) {
            accInput.focus();
            accInput.scrollIntoView({ behavior: "smooth", block: "center" });
          }
        }, 50);
      }
    }

    document.addEventListener("click", function (e) {
      const wrap = document.getElementById("add-menu-wrap");
      if (wrap && !wrap.contains(e.target)) {
        closeAddMenu();
      }
    });

    loadStateSafely();
    refreshSiteUrlBadge();
    renderTabsBar();
    renderParticipantsTable();
    renderAccountsTab();
    renderPdfList();
  </script>
</body>
</html>
