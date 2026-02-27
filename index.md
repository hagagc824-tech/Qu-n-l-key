import logging
import random
import string
import gspread
from oauth2client.service_account import ServiceAccountCredentials
from telegram import Update, InlineKeyboardButton, InlineKeyboardMarkup
from telegram.ext import Application, CommandHandler, CallbackQueryHandler, ContextTypes

# --- CẤU HÌNH ---
TOKEN_BOT = "8606739225:AAFLns2HFYPauHqmAa47Ad_moGeY-TV_jwc"
ADMIN_ID = 123456789  # <--- THAY ID CỦA BẠN VÀO ĐÂY
SHEET_ID = "ID_GOOGLE_SHEET_CUA_BAN" # <--- THAY ID SHEET VÀO ĐÂY

# Kết nối Google Sheet
def connect_sheet():
    scope = ["https://spreadsheets.google.com/feeds", "https://www.googleapis.com/auth/drive"]
    # Bạn cần file creds.json từ Google Cloud Console
    creds = ServiceAccountCredentials.from_json_keyfile_name("creds.json", scope)
    client = gspread.authorize(creds)
    return client.open_by_key(SHEET_ID).sheet1

def generate_key():
    code = ''.join(random.choice(string.ascii_uppercase + string.digits) for _ in range(8))
    return f"HDZ-{code}-VIP"

async def start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    user_id = update.effective_user.id
    if user_id == ADMIN_ID:
        kb = [
            [InlineKeyboardButton("➕ TẠO KEY MỚI", callback_data='gen')],
            [InlineKeyboardButton("📊 XEM DANH SÁCH KEY", url=f"https://docs.google.com/spreadsheets/d/{SHEET_ID}")]
        ]
        await update.message.reply_text("💎 **ADMIN PANEL**", reply_markup=InlineKeyboardMarkup(kb), parse_mode='Markdown')
    else:
        await update.message.reply_text("🚀 **HOANGDZ SYSTEM**\nLiên hệ @tranhoang2286 để mua Key.")

async def handle_callback(update: Update, context: ContextTypes.DEFAULT_TYPE):
    query = update.callback_query
    if query.data == 'gen' and query.from_user.id == ADMIN_ID:
        new_key = generate_key()
        try:
            sheet = connect_sheet()
            sheet.append_row([new_key, "Chưa dùng"])
            await query.message.reply_text(f"✅ ĐÃ TẠO KEY:\n`{new_key}`", parse_mode='Markdown')
        except Exception as e:
            await query.message.reply_text(f"❌ Lỗi kết nối Sheet: {e}")
    await query.answer()

if __name__ == '__main__':
    app = Application.builder().token(TOKEN_BOT).build()
    app.add_handler(CommandHandler("start", start))
    app.add_handler(CallbackQueryHandler(handle_callback))
    print("Bot đang chạy...")
    app.run_polling()
