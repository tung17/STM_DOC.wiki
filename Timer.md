### TIMER
``stm32f1xx_hal_tim.h``: Configure for timer

E.g:
```c
HAL_StatusTypeDef HAL_TIM_Base_Init(TIM_HandleTypeDef *htim)
```
**Parameter**
 * **htim**: configures timer
 ```c
 Example: 
  htim1.Instance = TIM1;
  htim1.Init.Prescaler = 40000; // config Precaler
  htim1.Init.CounterMode = TIM_COUNTERMODE_UP; // configure counter mode TIM_COUNTERMODE_UP,TIM_COUNTERMODE_DOWN
  htim1.Init.Period = 500; // configure value of counter register
  htim1.Init.ClockDivision = TIM_CLOCKDIVISION_DIV1; 
  htim1.Init.RepetitionCounter = 0;
  htim1.Init.AutoReloadPreload = TIM_AUTORELOAD_PRELOAD_ENABLE; 
 ```

E.g:
 ```c
HAL_StatusTypeDef HAL_TIM_ConfigClockSource(TIM_HandleTypeDef *htim, TIM_ClockConfigTypeDef *sClockSourceConfig)
 ```
**Parameter**
* **sClockSourceConfig**: configure clock timer Ex:sClockSourceConfig.ClockSource = TIM_CLOCKSOURCE_INTERNAL;

E.g:
```c
HAL_StatusTypeDef HAL_TIM_Base_Start(TIM_HandleTypeDef *htim): start timer
```
E.g:
```c
__HAL_TIM_GET_COUNTER(__HANDLE__): get current value of counter register
```
**Parameter**
* **__HANDLE__**: TIM_HandleTypeDef of timer example htim