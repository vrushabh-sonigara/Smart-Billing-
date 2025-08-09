# Swastik Sales Smart Retail Billing App
Version: Phase 1 – GST/CST Removed, Smart AI Search, Excel Inventory Import, Discount Support

## Overview
Swastik Sales is a simple, keyboard-optimized retail billing application designed specifically for Indian retail shops. This version is streamlined for fast billing without GST/CST tax complexities and includes smart AI-powered item search, inventory management, discount application, and data persistence using SQLite.

## Features
  Keyboard-driven billing workflow using Enter key for quick input.

Smart AI-powered item search:

Auto-suggest items by prefix search.

Frequently sold items appear on top dynamically.

Add discounts per item (amount) when billing.

Inventory management:

Add/edit items with unique Item Code.

Sort/filter inventory by Name, Rate, and Times Sold.

Import bulk items from Excel (.xlsx) with columns: Item Name, Rate, Code.

Configurable Shop Name that updates dynamically across the app.

Auto-save billing data locally in SQLite with invoice datetime and itemized lists.

Clean billing interface with no GST/CST tax fields or calculations.

Basic reports tab placeholder for future analytics and export.

Uses Python with Tkinter GUI, SQLite, and Pandas for backend and UI.
