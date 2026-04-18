import streamlit as st
import pandas as pd
from streamlit_barcode_scanner import st_barcode_scanner
import json
import os

# --- Page Config ---
st.set_page_config(page_title="Retail Pro Web", layout="wide")

# --- Custom CSS for Dark Theme ---
st.markdown("""
    <style>
    .main { background-color: #121212; color: white; }
    .stButton>button { width: 100%; border-radius: 5px; height: 3em; background-color: #00ff88; color: black; }
    </style>
    """, unsafe_content_type=True)

# --- Data Handling ---
def load_inventory():
    if os.path.exists("pos_data.json"):
        with open("pos_data.json", "r") as f:
            return json.load(f)
    return {"001": {"name": "Coffee", "price": 25.0}}

if 'cart' not in st.session_state:
    st.session_state.cart = []

inventory = load_inventory()

# --- Sidebar: Scanner & Actions ---
st.sidebar.title("💳 Checkout")
barcode = st_barcode_scanner()

if barcode:
    if barcode in inventory:
        item = inventory[barcode]
        st.session_state.cart.append({"Item": item['name'], "Price": item['price']})
        st.sidebar.success(f"Added {item['name']}")
    else:
        st.sidebar.error("Product not found!")

if st.sidebar.button("Clear Cart"):
    st.session_state.cart = []
    st.rerun()

# --- Main Screen: Inventory & Cart ---
col1, col2 = st.columns([2, 1])

with col1:
    st.header("🛒 Current Cart")
    if st.session_state.cart:
        df = pd.DataFrame(st.session_state.cart)
        st.table(df)
        
        total = sum(item['Price'] for item in st.session_state.cart)
        st.subheader(f"Total Amount: R {total:.2f}")
    else:
        st.info("Scan a product or use the manual add button.")

with col2:
    st.header("📦 Manual Add")
    selected_item = st.selectbox("Select Product", list(inventory.keys()), 
                                format_func=lambda x: inventory[x]['name'])
    if st.button("Add to Cart"):
        item = inventory[selected_item]
        st.session_state.cart.append({"Item": item['name'], "Price": item['price']})
        st.rerun()

    if st.button("Complete Sale"):
        if st.session_state.cart:
            st.balloons()
            st.success("Sale Recorded Successfully!")
            st.session_state.cart = []
