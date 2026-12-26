import os
import telebot
from telebot import types
import yt_dlp

# @BotFather bergan TOKEN ni shu yerga qo'ying:
BOT_TOKEN = "9010093655:AAFt9saWzolp270iSkmzr0jy83EVTM7Imrc"

bot = telebot.TeleBot(BOT_TOKEN)
user_links = {}

# /start buyrug'i
@bot.message_handler(commands=['start'])
def send_welcome(message):
    bot.reply_to(
        message,
        "👋 Salom! Menga **YouTube** yoki **Instagram** video ssilkasini yuboring.\n"
        "Men uni video yoki audio (MP3) shaklida yuklab beraman.",
        parse_mode="Markdown"
    )

# Ssilkani qabul qilish va tugmalarni chiqarish
@bot.message_handler(func=lambda message: message.text and ("youtube.com" in message.text or "youtu.be" in message.text or "instagram.com" in message.text))
def handle_link(message):
    url = message.text.strip()
    user_links[message.chat.id] = url

    markup = types.InlineKeyboardMarkup()
    btn_video = types.InlineKeyboardButton("🎬 Video yuklash", callback_data="video")
    btn_audio = types.InlineKeyboardButton("🎵 Audio (MP3)", callback_data="audio")
    markup.add(btn_video, btn_audio)

    bot.reply_to(message, "Qaysi formatda yuklab olamiz?", reply_markup=markup)

# Tugmalar bosilganda yuklash jarayoni
@bot.callback_query_handler(func=lambda call: call.data in ["video", "audio"])
def download_media(call):
    chat_id = call.message.chat.id
    url = user_links.get(chat_id)

    if not url:
        bot.answer_callback_query(call.id, "Ssilka eskirgan, qaytadan yuboring.")
        return

    bot.edit_message_text("⏳ Yuklanmoqda, biroz kuting...", chat_id, call.message.message_id)
    file_name = f"media_{chat_id}"

    try:
        if call.data == "video":
            ydl_opts = {
                'format': 'best[filesize<48M][ext=mp4]/best[ext=mp4]/best',
                'outtmpl': f'{file_name}.%(ext)s',
                'quiet': True
            }
        else:
            ydl_opts = {
                'format': 'bestaudio/best',
                'outtmpl': f'{file_name}.%(ext)s',
                'postprocessors': [{
                    'key': 'FFmpegExtractAudio',
                    'preferredcodec': 'mp3',
                    'preferredquality': '192',
                }],
                'quiet': True
            }

        with yt_dlp.YoutubeDL(ydl_opts) as ydl:
            info = ydl.extract_info(url, download=True)
            downloaded_file = ydl.prepare_filename(info)
            if call.data == "audio":
                downloaded_file = os.path.splitext(downloaded_file)[0] + ".mp3"

        # Fayl hajmini tekshirish (Telegram bot limiti 50 MB)
        file_size = os.path.getsize(downloaded_file) / (1024 * 1024)
        if file_size > 49:
            bot.send_message(chat_id, "❌ Kechirasiz, fayl hajmi 50 MB dan katta. Telegram botlar bundan katta fayl yubora olmaydi.")
        else:
            with open(downloaded_file, 'rb') as f:
                if call.data == "video":
                    bot.send_video(chat_id, f, caption="✅ Tayyor!")
                else:
                    bot.send_audio(chat_id, f, caption="✅ Tayyor!")

        # Server to'lib qolmasligi uchun faylni o'chirish
        if os.path.exists(downloaded_file):
            os.remove(downloaded_file)
        bot.delete_message(chat_id, call.message.message_id)

    except Exception as e:
        bot.edit_message_text(f"❌ Xatolik yuz berdi: Video yopiq profilga tegishli yoki yuklab bo'lmaydi.", chat_id, call.message.message_id)
        if os.path.exists(f"{file_name}.mp4"):
            os.remove(f"{file_name}.mp4")
        if os.path.exists(f"{file_name}.mp3"):
            os.remove(f"{file_name}.mp3")

print("Bot ishga tushdi...")
bot.infinity_polling()

