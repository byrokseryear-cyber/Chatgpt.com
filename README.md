# raffle_bot.py
# Telegram-бот для розыгрышей (работает в Pydroid 3)
# pip install pyTelegramBotAPI

import telebot
from telebot import types
import random
import json
import os
import time

# 🔧 Вставь сюда токен своего бота:
TOKEN = "8589290433:AAF_7_NFu_JeRMmQWA7E7WNX8ILMMa9SSS0"

DATA_FILE = "raffles.json"
bot = telebot.TeleBot(TOKEN, parse_mode="HTML")

# ---------------- ДАННЫЕ ----------------
def load_data():
    if os.path.exists(DATA_FILE):
        try:
            with open(DATA_FILE, "r", encoding="utf-8") as f:
                return json.load(f)
        except:
            return {}
    return {}

def save_data(data):
    with open(DATA_FILE, "w", encoding="utf-8") as f:
        json.dump(data, f, ensure_ascii=False, indent=2)

raffles = load_data()

# ---------------- ВСПОМОГАТЕЛЬНЫЕ ----------------
def make_name(user):
    if user.last_name:
        return f"{user.first_name} {user.last_name}"
    return user.first_name or user.username or f"user{user.id}"

# ---------------- КОМАНДЫ ----------------
@bot.message_handler(commands=['start','help'])
def cmd_help(msg):
    text = (
        "🎉 <b>Бот для розыгрышей</b>\n\n"
        "<b>Команды:</b>\n"
        "/new <имя> — создать розыгрыш\n"
        "/join <имя> — присоединиться\n"
        "/leave <имя> — выйти\n"
        "/list — список всех розыгрышей\n"
        "/participants <имя> — участники\n"
        "/pick <имя> — выбрать победителя\n"
        "/cancel <имя> — удалить розыгрыш (создатель)\n"
        "/help — помощь\n\n"
        "Работает в группах и в личных сообщениях. Данные сохраняются."
    )
    bot.reply_to(msg, text)

@bot.message_handler(commands=['new'])
def cmd_new(msg):
    parts = msg.text.split(maxsplit=1)
    if len(parts) < 2:
        bot.reply_to(msg, "Использование: /new <название>")
        return
    name = parts[1].strip()
    if name in raffles:
        bot.reply_to(msg, f"Розыгрыш <b>{name}</b> уже существует.")
        return

    raffles[name] = {
        "creator_id": msg.from_user.id,
        "creator_name": make_name(msg.from_user),
        "chat_id": msg.chat.id,
        "participants": {}
    }
    save_data(raffles)
    bot.reply_to(msg, f"🎉 Розыгрыш <b>{name}</b> создан!\nУчастники могут присоединяться с помощью /join {name}")

@bot.message_handler(commands=['join'])
def cmd_join(msg):
    parts = msg.text.split(maxsplit=1)
    if len(parts) < 2:
        bot.reply_to(msg, "Использование: /join <название>")
        return
    name = parts[1].strip()
    if name not in raffles:
        bot.reply_to(msg, "Такого розыгрыша нет.")
        return

    r = raffles[name]
    user_id = str(msg.from_user.id)
    if user_id in r["participants"]:
        bot.reply_to(msg, f"Ты уже участвуешь в <b>{name}</b> 🎫")
        return

    r["participants"][user_id] = make_name(msg.from_user)
    save_data(raffles)
    bot.reply_to(msg, f"✅ {make_name(msg.from_user)} присоединился к <b>{name}</b>!")

@bot.message_handler(commands=['leave'])
def cmd_leave(msg):
    parts = msg.text.split(maxsplit=1)
    if len(parts) < 2:
        bot.reply_to(msg, "Использование: /leave <название>")
        return
    name = parts[1].strip()
    if name not in raffles:
        bot.reply_to(msg, "Такого розыгрыша нет.")
        return
    r = raffles[name]
    user_id = str(msg.from_user.id)
    if user_id not in r["participants"]:
        bot.reply_to(msg, "Ты не участвуешь в этом розыгрыше.")
        return
    del r["participants"][user_id]
    save_data(raffles)
    bot.reply_to(msg, f"🚪 {make_name(msg.from_user)} покинул розыгрыш <b>{name}</b>.")

@bot.message_handler(commands=['list'])
def cmd_list(msg):
    if not raffles:
        bot.reply_to(msg, "Пока нет активных розыгрышей.")
        return
    text = "🎁 <b>Активные розыгрыши:</b>\n"
    for n, r in raffles.items():
        text += f"• <b>{n}</b> — участников: {len(r['participants'])}\n"
    bot.reply_to(msg, text)

@bot.message_handler(commands=['participants'])
def cmd_participants(msg):
    parts = msg.text.split(maxsplit=1)
    if len(parts) < 2:
        bot.reply_to(msg, "Использование: /participants <название>")
        return
    name = parts[1].strip()
    if name not in raffles:
        bot.reply_to(msg, "Такого розыгрыша нет.")
        return
    r = raffles[name]
    if not r["participants"]:
        bot.reply_to(msg, f"В <b>{name}</b> пока нет участников.")
        return
    text = f"👥 Участники <b>{name}</b>:\n"
    for p in r["participants"].values():
        text += f"• {p}\n"
    bot.reply_to(msg, text)

@bot.message_handler(commands=['pick'])
def cmd_pick(msg):
    parts = msg.text.split(maxsplit=1)
    if len(parts) < 2:
        bot.reply_to(msg, "Использование: /pick <название>")
        return
    name = parts[1].strip()
    if name not in raffles:
        bot.reply_to(msg, "Такого розыгрыша нет.")
        return

    r = raffles[name]
    if msg.from_user.id != r["creator_id"]:
        bot.reply_to(msg, "❌ Только создатель розыгрыша может выбрать победителя.")
        return

    if not r["participants"]:
        bot.reply_to(msg, f"В <b>{name}</b> нет участников.")
        return

    winner_id = random.choice(list(r["participants"].keys()))
    winner_name = r["participants"][winner_id]
    bot.reply_to(msg, f"🏆 Победитель розыгрыша <b>{name}</b> — <b>{winner_name}</b>!\nПоздравляем 🎉")

@bot.message_handler(commands=['cancel'])
def cmd_cancel(msg):
    parts = msg.text.split(maxsplit=1)
    if len(parts) < 2:
        bot.reply_to(msg, "Использование: /cancel <название>")
        return
    name = parts[1].strip()
    if name not in raffles:
        bot.reply_to(msg, "Такого розыгрыша нет.")
        return
    r = raffles[name]
    if msg.from_user.id != r["creator_id"]:
        bot.reply_to(msg, "❌ Только создатель розыгрыша может его удалить.")
        return
    del raffles[name]
    save_data(raffles)
    bot.reply_to(msg, f"🗑️ Розыгрыш <b>{name}</b> удалён.")

# ---------------- ЗАПУСК ----------------
print("🤖 Бот запущен и ждёт сообщений...")
while True:
    try:
        bot.polling(none_stop=True, interval=0, timeout=5)
    except Exception as e:
        print("Ошибка:", e)
        time.sleep(5)
        
