`On keypress event do the following`
    `-if key === ctrl do the following`
        `-Multiply Hero hitbox height value by 0.5`
        `-Within hero clip go to crouch down animation and stop on fully crouched frame`
        `-if key === D or key === right`
            `-Within hero clip go to crouch walk animation`
            `-change hero hero velocity.x value to hero.speed * hero.delta_time `
    `if key === A or key === left`
        `-Within hero clip go to crouch walk animation`
        `-change hero hero velocity.x value to hero.speed * hero.delta_time `
    `-if key === ctrl key lifted`
        `-within hero clip move from fully crouched frame and play crouched to standing animation`