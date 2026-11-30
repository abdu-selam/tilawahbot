# Tilawah Bot

A Telegram bot for exploring, listening to, and downloading Quran recitations from different reciters.

## Telegram Bot

**[Open Tilawah Bot on Telegram](https://t.me/tilawah_qari_bot)**

## Screenshots

|![Start Menu](screenshots/start.png)| ![Reciters](screenshots/reciters.png)|![Surahs](screenshots/surahs.png) |![Recitation](screenshots/recitation.png) |
|---|---|---|---|

## Features

- Browse available Quran reciters.
- Explore all 114 Surahs.
- Listen to Quran recitations.
- Download recitations directly through Telegram.

## Tech Stack

- **TypeScript** – Main programming language
- **grammY** – Telegram Bot Framework
- **MongoDB** – Database
- **Mongoose** – Database modeling

## Getting Started

### Clone the repository

```bash
git clone https://github.com/abdu-selam/tilawahbot.git
cd tilawahbot
```

### Install dependencies

```bash
npm install
```

### Environment Variables

Create a `.env` file:

```env
BOT_TOKEN=your_telegram_bot_token
MONGODB_URI=your_mongodb_connection_string
WEBHOOK_SECRET=your_webhook_secret

BOT_TOKEN=telegram_bot_token
MONGODB_URI=mongodb_connection_string
ADMIN=admin_telegram_user_id

PICTURE_CHANNEL_ID=picture_storage_channel_telegram_user_id
QURAN_CHANNEL_ID=audio_storage_channel_telegram_user_id

BOT_LINK=telegram_bot_username
PORT=port_for_express
```

### Run the bot

```bash
npm run dev
```

## Contributing

Contributions are welcome! Feel free to fork this repository and submit a pull request.

## License

See the [LICENSE](LICENSE) file for details.