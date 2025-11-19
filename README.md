



import telebot
import json
import os

TOKEN = "8544517599:AAEZjaRybhwDqTgQd8KHd94d6s8x8a1LINw"
CHANNEL = "Europbot9"  # بدون @

bot = telebot.TeleBot(8544517599:AAEZjaRybhwDqTgQd8KHd94d6s8x8a1LINw)

# -------------------------------
# تحميل البيانات أو إنشاء ملف جديد
# -------------------------------
if not os.path.exists("data.json"):
    with open("data.json", "w") as f:
        json.dump({}, f)

def load_data():
    with open("data.json", "r") as f:
        return json.load(f)

def save_data(data):
    with open("data.json", "w") as f:
        json.dump(data, f, indent=4)

# -------------------------------
# التحقق من الاشتراك الإجباري
# -------------------------------
def check_sub(user_id):
    try:
        member = bot.get_chat_member(f"@{Europbot9}", user_id)
        return member.status in ["member", "creator", "administrator"]
    except:
        return False

# -------------------------------
# الأوامر الأساسية
# -------------------------------
@bot.message_handler(commands=["start"])
def start(message):
    user = str(message.chat.id)
    data = load_data()

    if user not in data:
        data[user] = {"points": 0}
        save_data(data)

    if not check_sub(message.chat.id):
        bot.send_message(
            message.chat.id,
            f"🚸 يجب الاشتراك في القناة أولًا:\n\n👉 https://t.me/{CHANNEL}\n\n ثم أرسل /start"
        )
        return

    markup = telebot.types.ReplyKeyboardMarkup(resize_keyboard=True)
    markup.row("🎯 نقاطي", "➕ تجميع نقاط")
    markup.row("📩 رابط الإحالة")

    bot.send_message(
        message.chat.id,
        "اهلا بك في بوت تجميع النقاط 😄\nاختر من الازرار:",
        reply_markup=markup
    )

# -------------------------------
# زر معرفة نقاطي
# -------------------------------
@bot.message_handler(func=lambda m: m.text == "🎯 نقاطي")
def my_points(message):
    data = load_data()
    user = str(message.chat.id)
    pts = data[user]["points"]
    bot.send_message(message.chat.id, f"رصيدك الحالي: ⭐ {pts} نقطة")

# -------------------------------
# زر تجميع النقاط
# -------------------------------
@bot.message_handler(func=lambda m: m.text == "➕ تجميع نقاط")
def earn(message):
    data = load_data()
    user = str(message.chat.id)

    data[user]["points"] += 10  # يعطي 10 نقاط كل مرة
    save_data(data)

    bot.send_message(message.chat.id, "تم إضافة 10 نقاط إلى رصيدك ✔")

# -------------------------------
# رابط الإحالة
# -------------------------------
@bot.message_handler(func=lambda m: m.text == "📩 رابط الإحالة")
def referral(message):
    user = message.chat.id
    link = f"https://t.me/{bot.get_me().username}?start={user}"
    bot.send_message(message.chat.id, f"🔗 رابط الإحالة الخاص بك:\n{link}")

# -------------------------------
# تشغيل البوت
# -------------------------------
bot.infinity_polling()
