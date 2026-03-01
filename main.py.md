'''
display - окно
event - обработка событий
image - изображение
key - клавиатура
mixer - звук
'''
import pygame
import random

# Инициализация Pygame
pygame.init()

# Настройки окна
WIDTH = 500
HEIGHT = 600
win = pygame.display.set_mode((WIDTH, HEIGHT))
pygame.display.set_caption("Лови мяч")

# Цвета
WHITE = (255, 255, 255)
RED = (255, 0, 0)
BLUE = (0, 100, 255)
BLACK = (0, 0, 0)

try:
    pygame.mixer.music.load("background_song.mp3")  # Фоновая музыка
    pygame.mixer.music.play(-1)  # -1 = зациклено
except:
    print("⚠️ Звуковые файлы не найдены, игра запустится без звука")

try:
    background = pygame.image.load("background.jpg")
    background = pygame.transform.scale(background, (WIDTH, HEIGHT))
except:
    background = None
    print("⚠️ Фон не найден, используется белый экран")

# Настройки корзинки
basket_width = 100
basket_height = 20
basket_x = WIDTH // 2 - basket_width // 2
basket_y = HEIGHT - 40
basket_speed = 8

# Настройки мяча
ball_radius = 15
ball_x = random.randint(ball_radius, WIDTH - ball_radius)
ball_y = 0
ball_speed = 5

# Счёт
score = 0
font = pygame.font.SysFont("Arial", 28)

# Основной цикл игры
running = True
clock = pygame.time.Clock()

while running:
    clock.tick(60)  # 60 кадров в секунду

    # Обработка событий (закрытие окна)
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            running = False

    # Управление корзинкой
    keys = pygame.key.get_pressed()
    if keys[pygame.K_LEFT] and basket_x > 0:
        basket_x -= basket_speed
    if keys[pygame.K_RIGHT] and basket_x < WIDTH - basket_width:
        basket_x += basket_speed

    # Движение мяча
    ball_y += ball_speed

    # Проверка: поймали ли мяч
    if (basket_y < ball_y + ball_radius < basket_y + basket_height) and (basket_x < ball_x < basket_x + basket_width):
        score += 1
        ball_y = 0
        ball_x = random.randint(ball_radius, WIDTH - ball_radius)
        ball_speed += 0.3  # Увеличиваем скорость, чтобы стало сложнее

    # Проверка: мяч упал мимо корзинки
    if ball_y > HEIGHT:
        score = 0
        ball_y = 0
        ball_x = random.randint(ball_radius, WIDTH - ball_radius)
        ball_speed = 5  # Сбросить скорость

    # Отрисовка
    win.blit(background, (0, 0))

    # Мяч
    pygame.draw.circle(win, RED, (ball_x, int(ball_y)), ball_radius)

    # Корзинка
    pygame.draw.rect(win, BLUE, (basket_x, basket_y, basket_width, basket_height))

    # Отображение счёта
    score_text = font.render(f"Счёт: {score}", True, BLACK)
    win.blit(score_text, (10, 10))

    pygame.display.update()

pygame.quit()

'''
background_song.mp3
background.jpg / .png
'''