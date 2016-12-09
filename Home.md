import sense_hat
from time import sleep

sense = sense_hat.SenseHat()

path = [[0,3]]
length = 1
# 0 is right, 1 is down, 2 is left, 3 is up
dir = 0

w = (255, 255, 255)
e = ( 0, 0, 0)

def update_snake():
  if dir == 0:
    
  path.insert(0,)

def draw_snake():
  sense.clear() 
  for i in range(0, length): 
    sense.set_pixel(path[i][0],path[i][1], w)

while True: 
  for e in sense.stick.get_events(): 
    if e.action == sense_hat.ACTION_PRESSED:
      if e.direction == sense_hat.DIRECTION_UP and dir != 1:
        dir = 3
      elif e.direction == sense_hat.DIRECTION_DOWN and dir != 3:
        dir = 1
      elif e.direction == sense_hat.DIRECTION_LEFT and dir != 0:
        dir = 2
      elif e.direction == sense_hat.DIRECTION_RIGHT and dir != 2:
        dir = 0
  draw_snake()