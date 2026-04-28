# Task-manager-kitchen
Kitchen Task Manager — web interface connected to [BitChef](https://github.com/GiorgosRh/BitChef).

## Overview
Displays and tracks kitchen shift tasks for Helios & Ella (Sunwing Family Resorts, Rhodes 2026), fetched live from the BitChef backend server.

## BitChef Integration
- Fetches worker and shift task data from `https://helioskitch-mpdj7fvp.manus.space/api/kitchen`
- Auto-refreshes every 30 seconds
- Falls back to localStorage cache when offline