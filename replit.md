# Discord Invite Tracking Bot

## Overview

This is a Discord bot built with Python and discord.py that provides comprehensive invite tracking, giveaway management, and server administration tools for Discord servers. The bot tracks member invitations, manages server statistics, and provides moderation capabilities through slash commands and event monitoring.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Backend Architecture
- **Language**: Python 3.x with discord.py framework
- **Architecture Pattern**: Event-driven bot with modular command structure using Discord slash commands
- **Bot Framework**: Discord.py with full intents for comprehensive server monitoring and member tracking
- **Database Layer**: Custom SQLite wrapper class with threading locks for concurrent access safety
- **Deployment**: Flask-based keep-alive server designed for hosting on platforms like Replit

### Core Design Decisions

**Event-Driven Invite Tracking**: The bot implements sophisticated invite tracking by maintaining invite caches and comparing Discord invite statistics before and after member joins. This approach handles complex scenarios like vanity URLs, temporary invites, and invite expiration.

**Threaded Database Access**: The Database class uses threading locks to ensure data consistency when multiple operations access SQLite concurrently. This prevents race conditions during high-activity periods when multiple members join simultaneously.

**Configuration-Driven UI**: Colors, emojis, and message templates are centralized in configuration dictionaries (COLORS and EMOJIS), allowing easy theming and consistent visual presentation across all bot interactions.

**Stateless Command Design**: Each command operates independently without maintaining session state, making the bot resilient to restarts and scaling horizontally if needed.

### Database Schema
- **user_invites**: Tracks invite statistics per user per guild (total, left, fake, bonus, claimed invites)
- **invite_codes**: Stores Discord invite codes with metadata (creator, usage counts, creation timestamps)
- **invite_relationships**: Records who invited whom with join timestamps for detailed analytics
- **giveaways**: Manages giveaway events with participant tracking and winner selection

### Bot Event System
- **Member Join Events**: Automatically tracks invite usage and updates statistics
- **Invite Create/Delete Events**: Maintains synchronized invite cache for accurate tracking
- **Message Events**: Handles command processing and automated responses
- **Error Handling**: Global error handler prevents bot crashes and logs issues for debugging

## External Dependencies

### Core Dependencies
- **Discord.py**: Primary bot framework for Discord API interaction
- **SQLite3**: Built-in Python database for local data persistence
- **Flask**: Lightweight web server for keep-alive functionality on hosting platforms
- **Threading**: Python standard library for concurrent database access management

### Environment Configuration
- **DISCORD_TOKEN**: Required environment variable for bot authentication
- **Replit Hosting**: Designed for deployment on Replit with Flask keep-alive server
- **Port 5000**: Flask server runs on port 5000 for health checks and uptime monitoring

### Bot Permissions
- **All Intents**: Bot requires comprehensive Discord intents for invite tracking, member monitoring, and server management
- **Slash Commands**: Uses Discord's application command system for modern user interactions
- **Server Access**: Requires permissions to read invites, manage server, and access member data