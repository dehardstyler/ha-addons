# Tailscale Add-on (Auto-updating)

A copy of the official Tailscale Home Assistant add-on with a GitHub Actions workflow 
that automatically updates the Tailscale client version daily.

## Installation

Add this repository in Home Assistant:
1. Settings → Add-ons → Add-on Store
2. ⋮ menu → Repositories
3. Add: `https://github.com/YOUR_USERNAME/ha-addons`

## How it works

A GitHub Actions workflow runs daily, checks for new Tailscale releases, and automatically
updates the Dockerfile and bumps the add-on version. Home Assistant will then show a normal
update notification.