# Project-11.1.-1-Sand-Clock-
# Проект з програмування (11. 1. 1) "Піщаний годинник"
from tkinter import *
# Створення вікна
root = Tk()
root.geometry("500x600")
# Створення полотна, на якому буде зображуватись годинник
canva1 = Canvas(root, width = 500, height = 500, highlightthickness = 2,
                highlightbackground = "black", highlightcolor = "black", background = "white")
# Створення піску у верхній частині годинника
# Створення завіси для піску у верхній частині годинника
# Створення піску в нижній частині годинника
# Створення скляної частини піщаного годинника
points1 = [(240, 250), (180, 170), (320, 170), (260, 250), (320, 330), (180, 330)]
points2 = [220, 250, 160, 160, 340, 160, 280, 250, 340, 340, 160, 340]

from PIL import Image, ImageDraw, ImageTk

sand1 = canva1.create_rectangle(180, 250, 320, 500, fill = "black", tags = "sand")
curtain2 = canva1.create_rectangle(180, 330, 320, 250, width = 2, outline = "white", fill = "white")
sand2 = canva1.create_rectangle(180, 170, 320, 250, fill = "black", tags = "sand")
curtain1 = canva1.create_rectangle(180, 170, 320, 190, width = 2, outline = "white", fill = "white")
img = Image.new("RGBA", (500, 500), (255, 255, 255, 255))

draw = ImageDraw.Draw(img)
# Великий прямокутник
# "Отвір"
draw.polygon((240, 250, 180, 170, 320, 170, 260, 250, 320, 330, 180, 330),
        (0, 0, 0, 0), (0, 0, 0, 255), 2)# повна прозорість)
# Перетворення для tkinter
# a = None
a = ImageTk.PhotoImage(img)
# canva1.create_image(image=a)
c_0 = canva1.create_rectangle(0, 400, 500, 500, fill = "white", width=0, outline = "white")
c = canva1.create_image(250, 250, anchor="center", image=a)
sand_clock2 = canva1.create_polygon(points2, outline = "black", fill = "", width = 2, tags = "sand_clock")
sand_clock_initial_coords = canva1.coords(sand_clock2)
# Створення перегородки
canva1.create_line(260, 250, 210, 250, width = 5, tags = "partition")
canva1.create_oval(200, 245, 210, 255, width = 2, fill = "black", tags = "partition")
canva1.create_line(260, 250, 260, 260, width = 4, fill = "black", tags = "partition")
canva1.tag_raise("partition")
# ЗБЕРЕЖЕННЯ ПОЧАТКОВОГО СТАНУ PARTITION
partition_initial_coords = {}

for item in canva1.find_withtag("partition"):
    partition_initial_coords[item] = canva1.coords(item)

# Анімація відкривання
def animate_partition1():
    global steps
    global total_seconds
    try:
        total_seconds = int(ent.get())
        if total_seconds <= 0:
            raise ValueError
    except ValueError:
        return
    if steps > 0:
        canva1.move("partition", -1, 0)
        steps -= 1
        root.after(10, animate_partition1)
# Анімація закривання
def animate_partition2():
    global steps
    if steps <= 21:
        canva1.move("partition", 1, 0)
        steps += 1
        root.after(10, animate_partition2)
running = False
# after_id = None
remaining_seconds = 0
total_seconds = 0
animation_id = None
current_progress = 0
animation_step = 0.02
start_time = 0
sand_fall_delay = 0.8
visual_total_seconds = 0
paused_time = 0
curtain1_base = (180, 170, 320, 190)
curtain2_base = (180, 250, 320, 330)
steps_0 = 10
# Імпорт модуля повідомлення
from tkinter import messagebox
# Створення рядка введеня часу
ent = Entry(root, bg = "white", fg = "black", bd = 2,
            font = ("Times New Roman", 14))
ent.place(x = 80, y = 525, width = 195)
def on_focus_in(event):
    if ent.get() == "Введіть час у секундах...":
        ent.delete(0, END)
        ent.config(fg='black')
def on_focus_out(event):
    if ent.get() == "":
        ent.insert(0, "Введіть час у секундах...")
        ent.config(fg='gray')
ent.insert(0, "Введіть час у секундах...")
ent.config(fg='gray')
ent.bind("<FocusIn>", on_focus_in)
ent.bind("<FocusOut>", on_focus_out)
# Створення таймера
timer_label = Label(root, text="00:00", font=("Times New Roman", 24), highlightthickness=2,
                    highlightbackground="black")
timer_label.place(x=130, y=470)
sand_color = "black"
# Можливість вибору кольору піску
from tkinter import colorchooser
def ask_color():
    global sand_color
    color = colorchooser.askcolor(title = "Виберіть колір піску")
    if color[1]:
        sand_color = color[1]
        canva1.itemconfig(sand1, fill=sand_color)
        canva1.itemconfig(sand2, fill=sand_color)
color_selection_button = (Button(root, bd = 2, text="Color\nSelection",
            command = ask_color).place(x = 0, y = 525, width = 80, height = 50))
# Команда "старт"
def start():
    global steps
    global running, remaining_seconds, total_seconds, flipping
    if not flipping:
        if steps == 22:
            animate_partition1()
        if running:
            return
        if remaining_seconds == 0:
            try:
                total_seconds = int(ent.get())
                global visual_total_seconds
                visual_total_seconds = (total_seconds + sand_fall_delay)
                if total_seconds <= 0:
                    raise ValueError
                remaining_seconds = total_seconds
            except ValueError:
                messagebox.showerror("Помилка", "Введіть додатне число!")
                return
        global start_time
        running = True
        start_time = time.perf_counter() - paused_time
        global generate_grains
        generate_grains = True
        animate_sand()
# Імпорт модуля "time"
import time
def update_curtain1(elapsed):
    global current_progress
    progress = elapsed / (total_seconds - grain_fall_time)
    if progress < 0:
        progress = 0
    if progress > 1:
        progress = 1
    start_height = 20
    end_height = 80
    target_height = (start_height + (end_height - start_height) * progress)
    canva1.coords(curtain1, *curtain1_base)
    scale_factor = target_height / start_height
    canva1.scale(curtain1, 250, 170, 1, scale_factor)
def update_curtain2(elapsed):
    # затримка до появи нижнього піску
    delayed_elapsed = elapsed - grain_fall_time
    if delayed_elapsed < 0:
        delayed_elapsed = 0
    progress = delayed_elapsed / (total_seconds - grain_fall_time)
    if progress < 0:
        progress = 0
    if progress > 1:
        progress = 1
    start_height = 80
    end_height = 55
    target_height = (start_height - (start_height - end_height) * progress)
    # повернення до початкового стану
    canva1.coords(curtain2, *curtain2_base)
    scale_factor = target_height / start_height
    canva1.scale(curtain2, 250, 250, 1, scale_factor)
def animate_sand():
    global current_progress
    global animation_id
    global paused_time
    global remaining_seconds
    global running
    global generate_grains
    if not running and not generate_grains and len(grains) == 0:
        return
    elapsed = time.perf_counter() - start_time
    paused_time = elapsed
    # ПРОГРЕС АНІМАЦІЇ
    current_progress = elapsed / visual_total_seconds
    if current_progress > 1:
        current_progress = 1
    # КІНЕЦЬ ГЕНЕРАЦІЇ ПІЩИНОК
    if elapsed >= total_seconds - grain_fall_time:
        generate_grains = False
    # ЧАС ДЛЯ ТАЙМЕРА
    remaining_int = total_seconds - int(elapsed)
    if remaining_int < 0:
        remaining_int = 0
    hours = remaining_int // 3600
    mins = (remaining_int % 3600) // 60
    secs = remaining_int % 60
    timer_label.config(text=f"{hours:02}:{mins:02}:{secs:02}")
    # АНІМАЦІЇ ПІСКУ
    update_curtain1(elapsed)
    update_curtain2(elapsed)
    # СТВОРЕННЯ ПІЩИНОК
    if generate_grains:
        animate_appearance_falling_grains_of_sand()
    # РУХ ПІЩИНОК
    update_grains()
    # ПОВНЕ ЗАВЕРШЕННЯ
    if elapsed >= visual_total_seconds and len(grains) == 0:
        running = False
        timer_label.config(text="00:00:00")
        animate_partition2()
        messagebox.showinfo("Таймер", "Час вийшов")
        return
    animation_id = root.after(16, animate_sand)
grains = []
generate_grains = True
arrived_grains = 0
total_grains = 0
import random
def animate_appearance_falling_grains_of_sand():
    global grains
    if not generate_grains:
        return
    x = random.randint(240, 260)
    grain = canva1.create_oval(x - 1, 249, x + 1, 251, fill=sand_color, outline=sand_color)
    grains.append({"id": grain, "y": 250,"v": 0})
    global total_grains
    total_grains += 1
gravity = 234.375
grain_fall_time = 0.8
def update_grains():
    global grains
    global gravity
    dt = 0.016
    gravity = 234.375
    grains_to_remove = []
    for grain in grains:
        grain["v"] += gravity * dt
        grain["y"] += grain["v"] * dt
        coords = canva1.coords(grain["id"])
        x1 = coords[0]
        x2 = coords[2]
        canva1.coords(grain["id"], x1, grain["y"] - 1, x2, grain["y"] + 1)
        if grain["y"] >= 325:
            canva1.delete(grain["id"])
            grains_to_remove.append(grain)
            global arrived_grains
            arrived_grains += 1
    for grain in grains_to_remove:
        grains.remove(grain)
steps = 22
# Команда "стоп"
def stop():
    global steps
    global running
    global animation_id
    global paused_time
    global generate_grains
    generate_grains = False
    paused_time = time.perf_counter() - start_time
    running = False
    if steps == 0:
        animate_partition2()
    update_grains()
# Команда "скидання до початку"
def reset():
    global a
    global remaining_seconds
    global running
    global current_progress
    global paused_time
    global animation_id
    global current_angle
    current_angle = 0
    running = False
    # canva1.delete(sand_11)
    canva1.coords(sand_11, 0, 0, 0, 0)
    canva1.tag_raise(sand1)
    canva1.tag_raise(sand2)
    canva1.tag_raise(curtain1)
    canva1.tag_raise(curtain2)
    canva1.tag_raise(sand_clock2)
    canva1.tag_raise("partition")
    draw.polygon((240, 250, 180, 170, 320, 170, 260, 250, 320, 330, 180, 330),
                 (0, 0, 0, 0), (0, 0, 0, 255), 2)
    a = ImageTk.PhotoImage(img)
    canva1.itemconfig(c, image=a)
    canva1.coords(c, 250, 250)
    canva1.coords(sand_clock2, *sand_clock_initial_coords)
    # ВІДНОВЛЕННЯ PARTITION
    for item, coords in partition_initial_coords.items():
        canva1.coords(item, *coords)
    canva1.tag_raise(sand_clock2)
    canva1.tag_raise("partition")
    if animation_id is not None:
        root.after_cancel(str(animation_id))
        animation_id = None
    current_progress = 0
    paused_time = 0
    remaining_seconds = int(ent.get())
    hours = remaining_seconds // 3600
    mins = (remaining_seconds % 3600) // 60
    secs = remaining_seconds % 60
    timer_label.config(text=f"{hours:02}:{mins:02}:{secs:02}")
    canva1.coords(curtain1, 180, 170, 320, 190)
    canva1.coords(curtain2, 180, 330, 320, 250)
    # ПІСОК ВНИЗУ
    canva1.tag_lower(curtain1)
    canva1.tag_lower(curtain2)
    canva1.tag_lower(sand1)
    canva1.tag_lower(sand2)
    canva1.tag_lower(sand_11)
    # МАСКА ПОВЕРХ ПІСКУ
    canva1.tag_raise(c)
    # КОНТУР ЩЕ ВИЩЕ
    canva1.tag_raise(sand_clock2)
    # ПЕРЕГОРОДКА НАЙВИЩЕ
    canva1.tag_raise("partition")
flipping = False
import math
current_angle = 0
# from PIL import ImageTk
import math
from PIL import ImageTk
current_angle = 0
sand_11 = canva1.create_rectangle(0, 0, 0, 0, fill=sand_color, outline="white", width=2, )
def rotate_180(steps=60, delay=15):
    if running:
        return
    # if canva1.coords(curtain1) == (180, 170, 320, 190):
    #     return
    global current_angle
    global a
    global img
    canva1.itemconfig(sand_11, fill=sand_color)
    draw.polygon((240, 250, 260, 250, 320, 170, 180, 170),
                 (255, 255, 255, 255), (0, 0, 0, 255), 2)
    a = ImageTk.PhotoImage(img)
    canva1.image = a
    # СТВОРЕННЯ ФІГУРИ
    s = canva1.coords(curtain2)
    canva1.coords(sand_11, 100, 400, 400, s[3])
    canva1.tag_lower(sand_11)
    canva1.tag_lower(curtain2)
    canva1.tag_lower(sand1)
    canva1.tag_lower(curtain1)
    canva1.tag_lower(sand2)
    # ЦЕНТР ОБЕРТАННЯ
    cx, cy = canva1.coords(c)
    # ПОЧАТКОВІ КООРДИНАТИ POLYGON
    original_coords = canva1.coords(sand_clock2)
    # ЗБЕРЕЖЕННЯ ПОЧАТКОВИХ КООРДИНАТ PARTITION
    partition_items = canva1.find_withtag("partition")

    partition_original_coords = {}

    for item in partition_items:
        partition_original_coords[item] = canva1.coords(item)
    # ПОЧАТКОВІ КООРДИНАТИ RECTANGLE
    start_coords = canva1.coords(sand_11)
    x1, y1, x2, y2 = start_coords
    height = y2 - y1
    # КІНЦЕВА ПОЗИЦІЯ
    target_y = 190
    # АНІМАЦІЯ
    def animate(step):
        global current_angle
        global a
        # global flipping_opportunity
        # flipping = True
        # ПРОГРЕС
        t = step / steps
        # КУТ
        angle_deg = current_angle + 180 * t
        # Для Canvas знак міняємо
        angle = -math.radians(180 * t)
        # ПОВОРОТ PIL IMAGE
        rotated = img.rotate(180 * t, expand=False)
        a = ImageTk.PhotoImage(rotated)
        canva1.itemconfig(c, image=a)
        canva1.tag_raise(sand_clock2)
        canva1.tag_raise("partition")
        canva1.coords(c, cx, cy)
        # ПОВОРОТ POLYGON
        new_coords = []
        for i in range(0, len(original_coords), 2):
            x = original_coords[i]
            y = original_coords[i + 1]
            dx = x - cx
            dy = y - cy
            rx = dx * math.cos(angle) - dy * math.sin(angle)
            ry = dx * math.sin(angle) + dy * math.cos(angle)
            new_coords.extend([rx + cx, ry + cy])
        canva1.coords(sand_clock2, *new_coords)
        # ПОВОРОТ PARTITION У ТОЙ САМИЙ КАДР
        for item in partition_items:

            coords = partition_original_coords[item]

            rotated_coords = []

            for i in range(0, len(coords), 2):
                x = coords[i]
                y = coords[i + 1]

                dx = x - cx
                dy = y - cy

                rx = dx * math.cos(angle) - dy * math.sin(angle)
                ry = dx * math.sin(angle) + dy * math.cos(angle)

                rotated_coords.extend([rx + cx, ry + cy])

            canva1.coords(item, *rotated_coords)
        # РУХ ПРЯМОКУТНИКА ВГОРУ
        new_y = y1 + (target_y - y1) * t
        if new_y == 250:
            canva1.coords(sand_11, 250, new_y, x2, new_y+height)
        canva1.coords(sand_11, x1, new_y, x2, new_y + height)
        if step < steps:
            root.after(delay, lambda: animate(step + 1))
        else:
            current_angle = (current_angle + 180) % 360

    animate(0)
    # flipping_opportunity = False
start_button = (Button(root, bd = 2, text="Start", command = start).place(x = 275,
            y = 525, width = 50, height = 50))
stop_button = (Button(root, bd = 2, text="Stop", command = stop).place(x = 325,
            y = 525, width = 50, height = 50))
flip_button = (Button(root, bd = 2, text="Flip", command = rotate_180).place(x = 375,
            y = 525, width = 50, height = 50))
reset_button = (Button(root, bd = 2, text="Reset", command = reset).place(x = 425,
            y = 525, width = 50, height = 50))
canva1.pack()

root.mainloop()).place(x = 425,
            y = 525, width = 50, height = 50))
canva1.pack()

root.mainloop()
