Redback has an adaptive timestepper.  This means it can dynamically vary timestep size depending on how difficult the solve is.  Also, in the case where the sim crashes due to timestep being too large - "constitutive error" in the logs, it will automatically start back up with half the timestep size.

Even when a simulation doesn't crash, having too large/too small timestep impacts performance.  You can wring a lot of speed out of large sims by tweaking the timestepper.  This may be worth it if you have to run an exceptionally large problem, or run the same sim many hundreds of times.  Alternatively, you can selectively lower the timestep size at critical points in the sim to prevent crashes.

The input file part looks something like this (from my sandstone sims):

    [./timestep_function]
      type = ParsedFunction
      value = "if(m<1, 0.01,if(((m<4.5)+(n<4))>1,if(((m<4)+(n<3))>1, dt*1.05,dt),dt*0.9))"
      vals = 'num_nli dt max_returnmap_iter'
      vars = 'n dt m'
    [../]

>      type = ParsedFunction

This tells Redback that you will use a user-supplied function.

>      vals = 'num_nli dt max_returnmap_iter'
>      vars = 'n dt m'

assign the num_nli, dt, max_returnmap_iter postprocessors to variables n, dt, m respectively.  These values should be visible in the csv file.  Values are updated at each timestep.

>num_nli

number of non-linear iterations 

>max_returnmap_iter

number of return map iterations (this is zero in elasticity and >0 in plasticity)

>dt

last timestep size

    value = "if(m<1, 0.01,if(((m<4.5)+(n<4))>1,if(((m<4)+(n<3))>1, dt*1.05,dt),dt*0.9))"

This is the equation that controls timestep size.  Syntax is horrible because it all has to fit on one line.  With proper formatting it's not so bad:

    if(
      m<1, 
      0.01,
      if(
        ((m<4.5)+(n<4))>1,
        if(
          ((m<4)+(n<3))>1, 
          dt*1.05,
          dt
          ),
        dt*0.9
       )
    )

Explanation:

    if(x,y,z)

If condition-x, set timestep to y, otherwise set timestep to z.

    (m<4.5)+(n<4))>1

(boolean_x+boolean_y)>1 is logical AND.  Similarly, (boolean_x+boolean_y)>0 is logical OR. I can't find the proper syntax for logical operators anywhere so this will do.

    if(m<1,0.01, ...)

If m<1 (i.e. we're in elastic regime), set timestep-size to 0.01, otherwise {do stuff}.

    if(((m<4)+(n<3))>1, dt*1.05,dt)

If m<4.5 AND n<4, set next timestep size to 1.05 times current timestep size; otherwise no change.

The numbers in the above equation - 0.01, 4.5, 1.05, etc -- are obtained from trial and error.  Most likely they will be different for a different problem.  