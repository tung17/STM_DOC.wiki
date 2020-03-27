## System Control

``stm32f1xx_hal_rcc.h``
Configures the system clock for processor.

E.g:

```c
HAL_StatusTypeDef HAL_RCC_ClockConfig(RCC_ClkInitTypeDef  *RCC_ClkInitStruct, uint32_t FLatency);
```
**Parameter**:
 * **RCC_ClkInitStruct**: parameter for config clock type struct
```c
typedef struct paramete below defined in stm32xx_hal_rcc.h syntax ',' <=> or
{
  uint32_t ClockType;             /*!< The clock to be configured.
                                  value RCC_CLOCKTYPE_SYSCLK|RCC_CLOCKTYPE_HCLK|RCC_CLOCKTYPE_PCLK1|RCC_CLOCKTYPE_PCLK2 */

  uint32_t SYSCLKSource;          /*!< The clock source (SYSCLKS) used as system clock.
                                       value RCC_SYSCLKSOURCE_HSI,RCC_SYSCLKSOURCE_HSE,RCC_SYSCLKSOURCE_PLLCLK */

  uint32_t AHBCLKDivider;         /*!< The AHB clock (HCLK) divider. This clock is derived from the system clock (SYSCLK).
                                        value RCC_SYSCLK_DIV1,RCC_SYSCLK_DIV2,RCC_SYSCLK_DIV4,RCC_SYSCLK_DIV8,RCC_SYSCLK_DIV16,RCC_SYSCLK_DIV64,RCC_SYSCLK_DIV128,RCC_SYSCLK_DIV256,RCC_SYSCLK_DIV512*/

  uint32_t APB1CLKDivider;        /*!< The APB1 clock (PCLK1) divider. This clock is derived from the AHB clock (HCLK).
                                       Value RCC_HCLK_DIV1,RCC_HCLK_DIV2,RCC_HCLK_DIV4,RCC_HCLK_DIV8,RCC_HCLK_DIV16 */

  uint32_t APB2CLKDivider;        /*!< The APB2 clock (PCLK2) divider. This clock is derived from the AHB clock (HCLK).
                                       Value RCC_HCLK_DIV1,RCC_HCLK_DIV2,RCC_HCLK_DIV4,RCC_HCLK_DIV8,RCC_HCLK_DIV16 */
} RCC_ClkInitTypeDef;
```
* **FLatency**: Latency cycle defined in stm32xx_hal_flash.h value: FLASH_LATENCY_0,FLASH_LATENCY_1,FLASH_LATENCY_2

**Return**
```c
typedef enum
{
  HAL_OK       = 0x00U,
  HAL_ERROR    = 0x01U,
  HAL_BUSY     = 0x02U,
  HAL_TIMEOUT  = 0x03U
} HAL_StatusTypeDef;
```
E.g:
```c
__HAL_RCC_GPIOC_CLK_ENABLE() : Enable Gpio clock : change name GPIOC,GPIOB,GPIOA to configure
```
## GPIO

``stm32f1xx_hal_gpio.h``
Configures the gpio for processor.
E.g:
```c
void  HAL_GPIO_Init(GPIO_TypeDef  *GPIOx, GPIO_InitTypeDef *GPIO_Init): Configure GPIO pin
```
**Parameter**
 * **GPIOx**: address GPIO base value GPIOC,GPIOB,GPIOA,..
 * **GPIO_Init**: 
 ```c
typedef struct
{
  uint32_t Pin;       /*!< Specifies the GPIO pins to be configured.
                           value GPIO_PIN_13,GPIO_PIN_12,... */

  uint32_t Mode;      /*!< Specifies the operating mode for the selected pins.
                           value GPIO_MODE_INPUT,GPIO_MODE_OUTPUT_PP,GPIO_MODE_OUTPUT_OD,GPIO_MODE_AF_PP,.. */

  uint32_t Pull;      /*!< Specifies the Pull-up or Pull-Down activation for the selected pins.
                           Value GPIO_NOPULL,GPIO_PULLUP,GPIO_PULLDOWN */

  uint32_t Speed;     /*!< Specifies the speed for the selected pins.
                           Value GPIO_SPEED_FREQ_LOW,GPIO_SPEED_FREQ_MEDIUM,GPIO_SPEED_FREQ_HIGH */
} GPIO_InitTypeDef;
```
E.g:
```c
void HAL_GPIO_WritePin(GPIO_TypeDef *GPIOx, uint16_t GPIO_Pin, GPIO_PinState PinState): Configure GPIO pin Output Level
```

**Parameter**
 * **GPIOx**: Address Gpio base value GPIOC,GPIOA,GPIOB
 * **GPIO_Pin**: Address mapping value GPIO_PIN_13,GPIO_PIN_12,...
 * **PinState**: 0 or 1 <=> GPIO_PIN_RESET,GPIO_PIN_SET

E.g:
```c
GPIO_PinState HAL_GPIO_ReadPin(GPIO_TypeDef *GPIOx, uint16_t GPIO_Pin):read pin state
```
E.g:
```c
void HAL_GPIO_TogglePin(GPIO_TypeDef *GPIOx, uint16_t GPIO_Pin)
```