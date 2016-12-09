Welcome to the sense-hat-snake wiki!

sense = SenseHat()

path = [0,3]
length = 1
# 0 is right, 1 is down, 2 is left, 3 is up
dir = 0

w = (255, 255, 255)
e = ( 0, 0, 0)

def draw_snake():
  sense.clear() 
  for i in range(length): 
    sense.set_pixel(path[i-1][0],path[i-1][1], w)

while True: 
  events = sense_hat.stick.get_events() 
  for e in events: 
    if e.action == sense_hat.ACTION_PRESSED:
      if e.direction == DIRECTION_UP and dir != 1:
        dir = 3
      elif e.direction == DIRECTION_DOWN and dir != 3:
        dir = 1
      elif e.direction == DIRECTION_LEFT and dir != 0:
        dir = 2
      elif e.direction == DIRECTION_RIGHT and dir != 2:
        dir = 0
  draw_snake()