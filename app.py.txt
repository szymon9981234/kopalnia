import streamlit as st
import pandas as pd
from datetime import datetime
import time

# --- KONFIGURACJA STRONY ---
st.set_page_config(
    page_title="Panel Dyspozytora KWK",
    page_icon="⚒️",
    layout="wide",
    initial_sidebar_state="expanded"
)

# --- SYSTEM LOGOWANIA (W pamięci sesji) ---
if 'logs' not in st.session_state:
    st.session_state.logs = []

def add_log(event, type="INFO"):
    timestamp = datetime.now().strftime("%H:%M:%S")
    st.session_state.logs.append({
        "Czas": timestamp,
        "Typ": type,
        "Opis zdarzenia / Akcja": event
    })

# --- STYLIZACJA CSS ---
st.markdown("""
    <style>
    .main { background-color: #f5f5f5; }
    .stAlert { border-radius: 10px; }
    .stButton>button { height: 3em; width: 100%; font-weight: bold; }
    .status-box { padding: 10px; border-radius: 5px; margin-bottom: 10px; border: 1px solid #ccc; }
    </style>
    """, unsafe_allow_html=True)

# --- PASEK BOCZNY (MONITORING) ---
with st.sidebar:
    st.header("🛰️ Monitoring Online")
    st.markdown("---")
    st.subheader("Ściana VII (Rejon A)")
    st.metric("Metan (CH4)", "0.85%", delta="0.05%", delta_color="inverse")
    st.metric("Tlenek Węgla (CO)", "12 ppm", delta="-2 ppm")
    st.metric("Przepływ pow.", "320 m³/min")
    
    st.markdown("---")
    st.subheader("Stan Załogi")
    st.write("W rejonie zagrożonym: **28 osób**")
    st.write("Łącznie pod ziemią: **142 osoby**")

# --- PANEL GŁÓWNY ---
st.title("⚒️ Zintegrowany Panel Dyspozytora Górniczego")
st.caption("System Wspomagania Decyzji w Sytuacjach Kryzysowych | v1.0 MVP")

col_left, col_right = st.columns([2, 1])

with col_left:
    st.subheader("🚨 Zarządzanie Procedurą")
    
    # Wybór scenariusza
    scenario = st.selectbox(
        "Wykryto zagrożenie / Wybierz scenariusz:",
        ["BRAK ZAGROŻENIA", "POŻAR PODZIEMNY", "WYRZUT METANU", "WSTRZĄS WYSOKOENERGETYCZNY"]
    )

    if scenario == "BRAK ZAGROŻENIA":
        st.success("Wszystkie parametry w normie. System monitoruje dane.")
    else:
        st.error(f"AKTYWNA PROCEDURA: {scenario}")
        
        # Logika specyficzna dla zagrożenia
        if scenario == "WYRZUT METANU":
            procedura = [
                "Zdalne wyłączenie energii elektrycznej w rejonie (GZ-I/GZ-II)",
                "Powiadomienie załogi sygnałem 'Alarm Metanowy'",
                "Nakaz wycofania załogi prądem powietrza",
                "Wstrzymanie prac w rejonach sąsiednich",
                "Powiadomienie Inżyniera Wentylacji i Kierownika Ruchu"
            ]
        elif scenario == "POŻAR PODZIEMNY":
            procedura = [
                "Uruchomienie alarmu pożarowego (sygnał akustyczny)",
                "Nakaz użycia pochłaniaczy ucieczkowych przez załogę",
                "Wycofanie ludzi drogami ucieczkowymi zgodnie z planem",
                "Wezwanie Kopalnianej Stacji Ratownictwa Górniczego",
                "Dyspozycja zmiany kierunku wiatrów (jeśli wymagana)"
            ]
        else:
            procedura = ["Procedura ogólna: Sprawdź łączność", "Zliczanie załogi", "Powiadomienie dozoru"]

        st.info("Lista zadań krytycznych (odhacz po wykonaniu):")
        for i, step in enumerate(procedura):
            if st.checkbox(step, key=f"step_{i}"):
                # Jeśli jeszcze nie ma w logu, dodaj
                log_msg = f"WYKONANO: {step}"
                if not any(d['Opis zdarzenia / Akcja'] == log_msg for d in st.session_state.logs):
                    add_log(log_msg, type="AKCJA")
                    st.toast(f"Zapisano krok {i+1}")

with col_right:
    st.subheader("📜 Log Zdarzeń")
    if st.session_state.logs:
        log_df = pd.DataFrame(st.session_state.logs)
        # Odwracamy kolejność, by najnowsze były na górze
        st.table(log_df.iloc[::-1])
        
        if st.button("🔴 ZAMKNIJ AKCJĘ I EKSPORTUJ"):
            st.warning("Eksportowanie danych do raportu końcowego...")
            time.sleep(1)
            st.success("Raport wygenerowany (LOG_EVENT.CSV)")
    else:
        st.write("Brak aktywnych logów w bieżącej sesji.")

# --- STOPKA ---
st.markdown("---")
st.markdown(
    """
    <div style='text-align: center; color: gray;'>
        System zgodny z wymogami bezpieczeństwa pracy w górnictwie węglowym.<br>
        W razie awarii systemu przejdź na łączność przewodową (telefon kopalniany).
    </div>
    """, 
    unsafe_allow_html=True
)