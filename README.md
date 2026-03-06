# lunch-menu-sender
午餐菜单
import requests
import datetime

# ========== 配置区 ==========
SENDKEY = "SCT318972Ta1MmOqXNvijIeHEViarRMiG3"  # 替换为你的 SendKey
# ===========================

# 一周菜谱数据（周一至周五）
WEEKLY_MENU = {
    1: {  # 周一
        "荤": "红烧鸡翅",
        "素": "清炒莴笋片",
        "备注": "鸡翅炖烂一点，留汁拌饭"
    },
    2: {  # 周二
        "荤": "番茄滑蛋牛肉",
        "素": "蒜蓉西兰花",
        "备注": "牛肉用淀粉腌制更嫩"
    },
    3: {  # 周三
        "荤": "宫保鸡丁（免辣）",
        "素": "清炒土豆丝",
        "备注": "用番茄酱调味，孩子爱吃"
    },
    4: {  # 周四
        "荤": "照烧鸡排",
        "素": "玉米粒西兰花",
        "备注": "鸡腿肉去骨更嫩"
    },
    5: {  # 周五
        "荤": "土豆炖牛腩",
        "素": "清炒包菜丝",
        "备注": "牛腩炖久一点，土豆软烂"
    }
}

def get_next_week_menu():
    """生成下周一到周五的菜谱文本"""
    today = datetime.date.today()
    # 计算下周一日期
    days_until_monday = (7 - today.weekday()) % 7  # weekday: 0=周一,6=周日
    next_monday = today + datetime.timedelta(days=days_until_monday)

    lines = []
    lines.append(f"📅 **下周午饭菜谱（{next_monday.strftime('%Y年%m月%d')}起）**\n")

    for i in range(1, 6):
        day_str = next_monday + datetime.timedelta(days=i-1)
        weekday_names = ["一", "二", "三", "四", "五"]
        day_info = WEEKLY_MENU[i]
        lines.append(
            f"**周{weekday_names[i-1]} ({day_str.month}/{day_str.day})**\n"
            f"🍖 {day_info['荤']}\n"
            f"🥗 {day_info['素']}\n"
            f"💡 {day_info['备注']}\n"
        )
    return "\n".join(lines)

def send_via_serverchan(content):
    """通过 Server酱 推送到微信"""
    url = f"https://sctapi.ftqq.com/{SENDKEY}.send"
    data = {
        "title": "下周带饭菜谱已送达",
        "desp": content
    }
    resp = requests.post(url, data=data)
    if resp.json().get("code") == 0:
        print("发送成功")
    else:
        print("发送失败", resp.text)

if __name__ == "__main__":
    menu_text = get_next_week_menu()
    send_via_serverchan(menu_text)
