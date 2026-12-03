# RENJIAOHU_YJH
# 基于STM32F407的空气质量监测
STM32F407空气质量监测
## 项目简介
本项目使用STM32F407主控，ADC采集MP503气体传感器数据，FSMC并行驱动LCD屏幕，RGB三色灯 + 4颗LED做状态指示，板载按键实现人机交互。

### 功能清单
1. LCD三页面：实时监测页、统计页、关于页
2. 按键功能：K1翻页、K2统计清零、K3切换灵敏度档位、K4背光开关
3. RGB灯指示空气质量等级：优（绿色）、良（黄色）、差（红色）
4. 4颗LED作为浓度柱，气体浓度越高，点亮灯数量越多

### 硬件引脚
| 功能 | 引脚 |
| ---- | ---- |
| LCD FSMC并口 | PD、PE |
| 气体传感器 | PC3（ADC） |
| RGB三色灯 | PB0、PB1、PB2（共阳极） |
| LED浓度柱 | PE0~PE3 |
| 按键K1~K4 | PB12~PB15 |
| LCD背光 | PD2 |

### 开发环境
Keil MDK5 + STM32CubeMX

配置
<img width="1280" height="800" alt="屏幕截图 2026-12-03 115404" src="https://github.com/user-attachments/assets/10a9c668-5809-4a33-9d62-4387898fc6ef" />
<img width="1280" height="797" alt="屏幕截图 2026-12-03 115411" src="https://github.com/user-attachments/assets/32e1a0a9-ed23-4731-9520-cf0b266db7e5" />
<img width="1277" height="799" alt="屏幕截图 2026-12-03 115414" src="https://github.com/user-attachments/assets/8fb929b3-945d-469d-bba4-530a8d2ffe3a" />

主函数
#include "main.h"

#include "adc.h"

#include "gpio.h"

#include "fsmc.h"

/* Private includes ----------------------------------------------------------*/
/* USER CODE BEGIN Includes */
#include "lcd.h"

#include "rgb.h"

#include "air.h"

#include "ui.h"

#include "keys.h"

#include "led.h"
/* USER CODE END Includes */

/* Private typedef -----------------------------------------------------------*/
/* USER CODE BEGIN PTD */

/* USER CODE END PTD */

/* Private define ------------------------------------------------------------*/
/* USER CODE BEGIN PD */

/* USER CODE END PD */

/* Private macro -------------------------------------------------------------*/
/* USER CODE BEGIN PM */

/* USER CODE END PM */

/* Private variables ---------------------------------------------------------*/

/* USER CODE BEGIN PV */
static uint8_t  g_page;         /* 当前页面 0监测 1统计 2关于 */
static uint8_t  g_bl = 1;       /* 背光状态 */
static uint16_t g_raw;          /* 最近一次 ADC 原始值 */
static uint8_t  g_pct;          /* 相对浓度百分比 */
static uint8_t  g_lv;           /* 0=优 1=良 2=差 */
static uint32_t g_n;            /* 采样次数 */
static uint32_t g_sum;          /* 累加和，算平均 */
static uint16_t g_max;          /* 最大值 */
static uint16_t g_min;          /* 最小值 */
static uint32_t g_tAir;         /* 采集节拍 */
static uint32_t g_tSec;         /* 秒计时节拍 */
static uint32_t g_tKey;         /* 按键扫描节拍 */
/* USER CODE END PV */

/* Private function prototypes -----------------------------------------------*/
void SystemClock_Config(void);
/* USER CODE BEGIN PFP */
static void ui_show_page(uint8_t page);
/* USER CODE END PFP */

/* Private user code ---------------------------------------------------------*/
/* USER CODE BEGIN 0 */
/**
  * @brief  切页：重画顶栏页码 + 该页内容
  */
static void ui_show_page(uint8_t page)
{
  UI_DrawHeader(page);

  switch (page)
  {
    case UI_PAGE_STAT:
      UI_DrawStat(g_n, g_max, g_min,
                  (g_n > 0U) ? (g_sum / g_n) : 0U,
                  HAL_GetTick() / 1000U,
                  AIR_GetSensitivity());
      break;

    case UI_PAGE_ABOUT:
      UI_DrawAbout();
      break;

    default:
      UI_DrawMonitor();
      UI_MonitorValues(g_raw, g_pct, g_lv, AIR_GetSensitivity(), g_n);
      break;
  }
}
/* USER CODE END 0 */

/**
  * @brief  The application entry point.
  * @retval int
  */
int main(void)
{

  /* USER CODE BEGIN 1 */

  /* USER CODE END 1 */

  /* MCU Configuration--------------------------------------------------------*/

  /* Reset of all peripherals, Initializes the Flash interface and the Systick. */
  HAL_Init();

  /* USER CODE BEGIN Init */

  /* USER CODE END Init */

  /* Configure the system clock */
  SystemClock_Config();

  /* USER CODE BEGIN SysInit */

  /* USER CODE END SysInit */

  /* Initialize all configured peripherals */
  MX_GPIO_Init();
  MX_ADC1_Init();
  MX_FSMC_Init();
  /* USER CODE BEGIN 2 */
  /* 上电顺序：屏 -> 指示灯 -> 传感器 -> 按键 -> 界面 */
  LCD_Init();
  RGB_Init();
  LED_Init();
  AIR_Init();
  KEYS_Init();
  UI_Init();

  g_raw = AIR_ReadAvg(6);
  g_pct = AIR_Percent(g_raw);
  g_lv  = AIR_Level(g_raw);

  g_n   = 1;
  g_sum = g_raw;
  g_max = g_raw;
  g_min = g_raw;

  UI_MonitorValues(g_raw, g_pct, g_lv, AIR_GetSensitivity(), g_n);
  RGB_SetLevel(g_lv);
  LED_Update(g_pct, g_lv);

  g_page = UI_PAGE_MONITOR;
  g_tAir = HAL_GetTick();
  g_tSec = g_tAir;
  g_tKey = g_tAir;
  /* USER CODE END 2 */

  /* Infinite loop */
  /* USER CODE BEGIN WHILE */
  while (1)
  {
    /* USER CODE END WHILE */

    /* USER CODE BEGIN 3 */
    /* 1) 每 10ms 扫描一次按键，只有"新按下"才返回事件 */
    if ((HAL_GetTick() - g_tKey) >= 10U)
    {
      uint8_t ev;

      g_tKey = HAL_GetTick();
      ev = KEYS_Scan();

      if (ev & KEY_EV1)                     /* K1：翻页 */
      {
        g_page = (uint8_t)((g_page + 1U) % UI_PAGE_NUM);
        ui_show_page(g_page);
      }

      if (ev & KEY_EV2)                     /* K2：清零统计 */
      {
        g_n   = 0;
        g_sum = 0;
        g_max = g_raw;
        g_min = g_raw;

        if (g_page == UI_PAGE_STAT) ui_show_page(UI_PAGE_STAT);
        else if (g_page == UI_PAGE_MONITOR)
          UI_MonitorValues(g_raw, g_pct, g_lv, AIR_GetSensitivity(), g_n);
      }

      if (ev & KEY_EV3)                     /* K3：灵敏度 宽松->标准->严格 */
      {
        uint8_t s = (uint8_t)((AIR_GetSensitivity() + 1U) % 3U);

        AIR_SetSensitivity(s);
        g_lv = AIR_Level(g_raw);
        RGB_SetLevel(g_lv);
        LED_Update(g_pct, g_lv);

        if (g_page == UI_PAGE_MONITOR)
          UI_MonitorValues(g_raw, g_pct, g_lv, s, g_n);
        else
          ui_show_page(g_page);
      }

      if (ev & KEY_EV4)                     /* K4：背光开关 */
      {
        g_bl = (uint8_t)(g_bl ? 0U : 1U);
        if (g_bl) LCD_BL_ON();
        else      LCD_BL_OFF();

        UI_DrawBacklight(g_bl);             /* 屏上同步提示，便于确认按键是否被识别 */
      }
    }

    /* 2) 每 300ms 采一次空气质量 */
    if ((HAL_GetTick() - g_tAir) >= 300U)
    {
      g_tAir = HAL_GetTick();

      g_raw = AIR_ReadAvg(4);
      g_pct = AIR_Percent(g_raw);
      g_lv  = AIR_Level(g_raw);

      g_n++;
      g_sum += g_raw;
      if (g_raw > g_max) g_max = g_raw;
      if (g_raw < g_min) g_min = g_raw;

      RGB_SetLevel(g_lv);
      LED_Update(g_pct, g_lv);

      if (g_page == UI_PAGE_MONITOR)
      {
        UI_MonitorValues(g_raw, g_pct, g_lv, AIR_GetSensitivity(), g_n);
      }
    }

    /* 3) 统计页每秒刷新一次 */
    if ((HAL_GetTick() - g_tSec) >= 1000U)
    {
      g_tSec = HAL_GetTick();

      if (g_page == UI_PAGE_STAT)
      {
        UI_DrawStat(g_n, g_max, g_min,
                    (g_n > 0U) ? (g_sum / g_n) : 0U,
                    g_tSec / 1000U,
                    AIR_GetSensitivity());
      }
    }
  }
  /* USER CODE END 3 */
}

/**
  * @brief System Clock Configuration
  * @retval None
  */
void SystemClock_Config(void)
{
  RCC_OscInitTypeDef RCC_OscInitStruct = {0};
  RCC_ClkInitTypeDef RCC_ClkInitStruct = {0};

  /** Configure the main internal regulator output voltage
  */
  __HAL_RCC_PWR_CLK_ENABLE();
  __HAL_PWR_VOLTAGESCALING_CONFIG(PWR_REGULATOR_VOLTAGE_SCALE1);

  /** Initializes the RCC Oscillators according to the specified parameters
  * in the RCC_OscInitTypeDef structure.
  */
  RCC_OscInitStruct.OscillatorType = RCC_OSCILLATORTYPE_HSE;
  RCC_OscInitStruct.HSEState = RCC_HSE_ON;
  RCC_OscInitStruct.PLL.PLLState = RCC_PLL_ON;
  RCC_OscInitStruct.PLL.PLLSource = RCC_PLLSOURCE_HSE;
  RCC_OscInitStruct.PLL.PLLM = 25;
  RCC_OscInitStruct.PLL.PLLN = 336;
  RCC_OscInitStruct.PLL.PLLP = RCC_PLLP_DIV2;
  RCC_OscInitStruct.PLL.PLLQ = 4;
  if (HAL_RCC_OscConfig(&RCC_OscInitStruct) != HAL_OK)
  {
    Error_Handler();
  }

  /** Initializes the CPU, AHB and APB buses clocks
  */
  RCC_ClkInitStruct.ClockType = RCC_CLOCKTYPE_HCLK|RCC_CLOCKTYPE_SYSCLK
                              |RCC_CLOCKTYPE_PCLK1|RCC_CLOCKTYPE_PCLK2;
  RCC_ClkInitStruct.SYSCLKSource = RCC_SYSCLKSOURCE_PLLCLK;
  RCC_ClkInitStruct.AHBCLKDivider = RCC_SYSCLK_DIV1;
  RCC_ClkInitStruct.APB1CLKDivider = RCC_HCLK_DIV4;
  RCC_ClkInitStruct.APB2CLKDivider = RCC_HCLK_DIV2;

  if (HAL_RCC_ClockConfig(&RCC_ClkInitStruct, FLASH_LATENCY_5) != HAL_OK)
  {
    Error_Handler();
  }
}

/* USER CODE BEGIN 4 */

/* USER CODE END 4 */

/**
  * @brief  This function is executed in case of error occurrence.
  * @retval None
  */
void Error_Handler(void)
{
  /* USER CODE BEGIN Error_Handler_Debug */
  /* User can add his own implementation to report the HAL error return state */
  __disable_irq();
  while (1)
  {
  }
  /* USER CODE END Error_Handler_Debug */
}
#ifdef USE_FULL_ASSERT
/**
  * @brief  Reports the name of the source file and the source line number
  *         where the assert_param error has occurred.
  * @param  file: pointer to the source file name
  * @param  line: assert_param error line source number
  * @retval None
  */
void assert_failed(uint8_t *file, uint32_t line)
{
  /* USER CODE BEGIN 6 */
  /* User can add his own implementation to report the file name and line number,
     ex: printf("Wrong parameters value: file %s on line %d\r\n", file, line) */
  /* USER CODE END 6 */
}
#endif /* USE_FULL_ASSERT */


[核心代码展示.md](https://github.com/user-attachments/files/35781699/default.md)
