# 56-


import pygame

pygame.init()

screen = pygame.display.set_mode((800, 600))
clock = pygame.time.Clock()

# Загружаем кадры анимации
walk_frames = [
    pygame.image.load("Distroyobject.png"),
    pygame.image.load("0.png")
]

# Начальные параметры
x = 100
y = 300
speed = 5

current_frame = 0
animation_timer = 0
animation_speed = 100  # миллисекунды между кадрами

running = True

while running:
    dt = clock.tick(60)

    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            running = False

    keys = pygame.key.get_pressed()

    moving = False

    if keys[pygame.K_RIGHT]:
        x += speed
        moving = True

    if keys[pygame.K_LEFT]:
        x -= speed
        moving = True

    if keys[pygame.K_UP]:
        y -= speed
        moving = True

    if keys[pygame.K_DOWN]:
        y += speed
        moving = True

    # Анимация ходьбы
    if moving:
        animation_timer += dt

        if animation_timer >= animation_speed:
            current_frame = (current_frame + 1) % len(walk_frames)
            animation_timer = 0
    else:
        current_frame = 0
        animation_timer = 0

    # Отрисовка
    screen.fill((30, 30, 30))

    screen.blit(walk_frames[current_frame], (x, y))

    pygame.display.update()

pygame.quit()
