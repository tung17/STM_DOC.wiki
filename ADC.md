### ADC
 ``stm32f1xx_hal_adc.h``:Define function config adc

E.g:

```c
HAL_StatusTypeDef HAL_ADC_Init(ADC_HandleTypeDef* hadc): Config adc parameter
```

**Parameter**: hadc Example:
```c
  hadc1.Instance = ADC1;
  hadc1.Init.ScanConvMode = ADC_SCAN_DISABLE;
  hadc1.Init.ContinuousConvMode = ENABLE;
  hadc1.Init.DiscontinuousConvMode = DISABLE;
  hadc1.Init.ExternalTrigConv = ADC_SOFTWARE_START;
  hadc1.Init.DataAlign = ADC_DATAALIGN_RIGHT;
  hadc1.Init.NbrOfConversion = 1;
```

E.g:

```c
HAL_StatusTypeDef HAL_ADC_ConfigChannel(ADC_HandleTypeDef* hadc, ADC_ChannelConfTypeDef* sConfig): Config Channel
```
**Parameter**
* **hadc**: like above
* **sConfig**: Example
```c
  sConfig.Channel = ADC_CHANNEL_1;
  sConfig.Rank = ADC_REGULAR_RANK_1;
  sConfig.SamplingTime = ADC_SAMPLETIME_1CYCLE_5;
```

E.g:
```c
uint32_t HAL_ADC_GetValue(ADC_HandleTypeDef* hadc): get ADC value
```
### Excute logic in interupt ADC

```c
void ADC1_2_IRQHandler(void)
{
  /* USER CODE BEGIN ADC1_2_IRQn 0 */

  /* USER CODE END ADC1_2_IRQn 0 */
  HAL_ADC_IRQHandler(&hadc1);
  /* USER CODE BEGIN ADC1_2_IRQn 1 */

  /* USER CODE END ADC1_2_IRQn 1 */
}
```