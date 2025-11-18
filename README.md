import pygame
import random

pygame.init()
screen = pygame.display.set_mode((800, 400))
pygame.display.set_caption("Jumanji Snake Game")
clock = pygame.time.Clock()
font = pygame.font.Font(None, 50)

# High score
HS_FILE = "highscore.txt"
def load_highscore():
    try:
        with open(HS_FILE, "r") as f:
            return int(f.read())
    except FileNotFoundError:
        return 0

def save_highscore(score):
    with open(HS_FILE, "w") as f:
        f.write(str(score))

# Load backgrounds
menu_bg = pygame.image.load("snake_menu_background.jpg")
menu_bg = pygame.transform.scale(menu_bg, (800, 400))

game_bg = pygame.image.load("gameplay_background.jpeg")
game_bg = pygame.transform.scale(game_bg, (800, 400))

food = pygame.image.load('snake_graphics/Graphics/apple.png')

# To change obstacle number
NUM_OBSTACLES = 10

# -------- MENU --------
def menu(highscore):
    while True:
        screen.blit(menu_bg, (0, 0))
        screen.blit(font.render("Welcome to the Jungle!", True, 'black'), (150,100))
        screen.blit(font.render("Press SPACE to start!", True, 'black'), (200,200))
        screen.blit(font.render("High Score: "+str(highscore), True, 'black'), (280,280))
        screen.blit(font.render("Press Q to Quit", True, 'black'), (280,330))
        pygame.display.update()

        for e in pygame.event.get():
            if e.type == pygame.QUIT:
                try: pygame.quit()
                except: pass
                return
            if e.type == pygame.KEYDOWN:
                if e.key == pygame.K_SPACE: return
                if e.key == pygame.K_q:
                    try: pygame.quit()
                    except: pass
                    return

# -------- GAME --------
def game_loop(highscore):
    snake = [[15,15],[14,15],[13,15]]
    direction = [1,0]
    food = [17,10]
    score = 0

    # Generate obstacles safely
    obstacles = []
    while len(obstacles) < NUM_OBSTACLES:
        pos = [random.randint(0,39), random.randint(0,19)]
        if pos not in snake and pos != food and pos not in obstacles:
            obstacles.append(pos)

    while True:
        for e in pygame.event.get():
            if e.type == pygame.QUIT:
                try: pygame.quit()
                except: pass
                return highscore
            if e.type == pygame.KEYDOWN:
                if e.key == pygame.K_w and direction!=[0,1]: direction=[0,-1]
                if e.key == pygame.K_s and direction!=[0,-1]: direction=[0,1]
                if e.key == pygame.K_a and direction!=[1,0]: direction=[-1,0]
                if e.key == pygame.K_d and direction!=[-1,0]: direction=[1,0]

        # Move snake
        head = [snake[0][0]+direction[0], snake[0][1]+direction[1]]
        snake.insert(0, head)

        # Eat food
        if head==food:
            score += 1
            food = [random.randint(0,39), random.randint(0,19)]
            # Make sure food doesn’t spawn on obstacles
            while food in obstacles or food in snake:
                food = [random.randint(0,39), random.randint(0,19)]
        else:
            snake.pop()

        # Collisions
        if (head[0]<0 or head[0]>=40 or head[1]<0 or head[1]>=20 or head in snake[1:] or head in obstacles):
            if score>highscore:
                save_highscore(score)
                highscore=score
            return highscore

        # Draw background
        screen.blit(game_bg, (0, 0))

        # Draw snake
        for b in snake: pygame.draw.rect(screen, 'green', (b[0]*20,b[1]*20,20,20))

        # Draw food
        pygame.draw.rect(screen, 'red', (food[0]*20,food[1]*20,20,20))

        # Draw obstacles
        for o in obstacles: pygame.draw.rect(screen, 'brown', (o[0]*20,o[1]*20,20,20))

        # Draw score + high score
        screen.blit(font.render(f"Score: {score}", True, 'black'), (10,10))
        screen.blit(font.render(f"High: {highscore}", True, 'black'), (650,10))

        pygame.display.update()
        clock.tick(10)

# -------- MAIN --------
highscore = load_highscore()
while True:
    menu(highscore)
    highscore = game_loop(highscore)
