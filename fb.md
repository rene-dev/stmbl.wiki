# stmbl v3 v4

Connected to stmbl via Servoterm:

1. Set your feedback type `conf0.fb_type = 1` (look in the [code](https://github.com/rene-dev/stmbl/blob/master/src/link.h#L4-L20)).

2. Save the config `save`

3. Reset STMBL `reset`

4. Turn your motor and look for the red line in Servoterm

5. Set feedback direction `conf0.fb_rev = 1` (right hand rule: ccw motor rotation = positive fb velocity)

6. For encoders set feedback resolution `conf0.fb_res = 1024` (in lines/rev * 4)

6. For resolvers set feedback pole count `fb_polecount = 1` (one motor revolution = one positive zero crossing of the red line, test this by turning the motor by hand)

7. Save the config `save`

# stmbl v4-new-hal

1. Use servoterm from new-hal branch
2. Use servoterm to input config
3. TODO