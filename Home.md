Welcome to the sense-hat-snake wiki!
from sense_hat import SenseHat, ACTION_PRESSED
import time

sense = SenseHat()

path = [[0,3]]
length = 1

w = (255, 255, 255)
e = (  0,   0,   0)

def draw_snake():
  sense.clear()
  for i in range(length):
    sense.set_pixel(path[i-1][0],path[i-1][1], w)

while True: 
    events = sense_hat.stick.get_events()
    for e in events:
      if 
    draw_snake()