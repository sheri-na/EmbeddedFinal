#include <ti/devices/msp/msp.h>
#include "../LP_MSPM0G3507_SW/LP_MSPM0G3507/bsp.h"
#include "../LP_MSPM0G3507_SW/LP_MSPM0G3507/timer.h"
#include "../LP_MSPM0G3507_SW/LP_MSPM0G3507/tone_pitch.h"
#include <stdint.h>

#define PROJECT_CLOCK_FREQUENCY 4000000u
#define TIMERA1_AS_GPT ((GPTIMER_Regs *)TIMA1)

// ------------------- BPM + Note Lengths -------------------
#define BPM           170u
#define QUARTER_MS    (60000u / BPM)
#define EIGHTH_MS     (QUARTER_MS / 2)
#define SIXTEENTH_MS    (EIGHTH_MS/2)
#define HALF_MS       (QUARTER_MS * 2)   


// DANCE OF THE SUGARPLUM FAIRY MELODY 
uint32_t melody_freq[] = {
    // ==== MEASURE 1 ====
    NOTE_E3,   // quarter
    NOTE_B3,   // quarter
    NOTE_E3,   // quarter
    NOTE_C4,   // quarter

    // ==== MEASURE 2 ====
    NOTE_E3,   // quarter
    NOTE_CS4,   // quarter
    NOTE_E3,   // quarter
    NOTE_C4,   // quarter

    // MEASURE 3
    NOTE_E3,   // quarter
    NOTE_B3,   // quarter
    NOTE_E3,   // quarter
    NOTE_C4,   // quarter

    // MEASURE 4
    NOTE_E3,   // quarter
    NOTE_CS4,   // quarter
    NOTE_E3,   // quarter
    NOTE_C4,   // quarter

     // MEASURE 5
    NOTE_G5,   // eighth
    NOTE_E5,   // eighth
    NOTE_G5,   // quarter
    NOTE_FS5,   // quarter

     // MEASURE 6
    NOTE_DS5,   //quarter //E FLAT
    NOTE_E5,   // quarter
    NOTE_D5,   //eighth
    NOTE_D5,   // eighth
    NOTE_D5,   // quarter

    // MEASURE 7
    NOTE_CS5,   // eighth 
    NOTE_CS5,   // eighth
    NOTE_CS5,   // quarter

    
    // MEASURE 8
    NOTE_C5,   // eighth 
    NOTE_C5,   // eighth
    NOTE_C5,   // quarter
    
    
    // MEASURE 9
    NOTE_B4,   // eighth 
    NOTE_E5,   // eighth
    NOTE_C5,   // eighth
    NOTE_E5,   // eighth
    NOTE_B4,    // quarter

    // CLEFT measure 1
    NOTE_E4,    //sixteenth
    NOTE_D4,    //sixteenth
    NOTE_C3,    //sixteenth
    NOTE_B3,    //sixteenth
    NOTE_AS3,   // half
    
    // MEASURE 10
    NOTE_G5,    //eighth 
    NOTE_FS5,   // eighth
    NOTE_G5,   // quarter
    NOTE_FS5,    // quarter

    // MEASURE 11
    NOTE_C6,   // quarter 
    NOTE_B5,   // quarter
    NOTE_G5,   // eighth
    NOTE_G5,   // eighth
    NOTE_G5,   // quarter 
       
    // MEASURE 12
    NOTE_FS5,   // eighth 
    NOTE_FS5,   // eighth
    NOTE_FS5,   // quarter

    // MEASURE 13
    NOTE_E5,   // eighth 
    NOTE_E5,   // eighth
    NOTE_E5,   // quarter

    // MEASURE 14
    NOTE_DS5,   // eighth
    NOTE_FS5,   // eighth
    NOTE_E5,    // eighth
    NOTE_FS5,   // eighth
    NOTE_DS5,   // quarter 

    //MEASURE 15
    NOTE_G5,    // eighth
    NOTE_E5,    // eighth
    NOTE_G5,    // quarter 
    NOTE_FS5,   // quarter 

    // MEASURE 16
    NOTE_DS5,   // quarter 
    NOTE_E5,    // quarter 
    NOTE_D5,    // eighth
    NOTE_D5,    // eighth
    NOTE_D5,    // quarter

    //  MEASURE 17
    NOTE_CS5,   // eighth
    NOTE_CS5,   // eighth
    NOTE_CS5,   // quarter

    //  MEASURE 18
    NOTE_C5,   // eighth
    NOTE_C5,   // eighth
    NOTE_C5,   // quarter

    // MEASURE 19
    NOTE_B4,   // eighth
    NOTE_E5,   // eighth
    NOTE_C5,    // eighth
    NOTE_E5,   // eighth
    NOTE_B4,    //quarter

    // CLEFT MEASURE 2
    NOTE_G3,    //sixteenth
    NOTE_FS3,   //sixteenth
    NOTE_E3,    //sixteenth
    NOTE_D3,    //sixteenth
    NOTE_CS3,   //half

    // MEASURE 20
    NOTE_E5,    //eightH
    NOTE_CS5,   //eighth
    NOTE_E5,      //quarter
    NOTE_DS5,    //quarter

    //MEASURE 21
    NOTE_D5,    //eighth
    NOTE_B4,    //eighth
    NOTE_D5,    //quarter
    NOTE_CS5,   //quarter

    //MEASURE22
    NOTE_C5,    //eighth
    NOTE_A4,    //eighth
    NOTE_C5,    //quarter
    NOTE_B4,    //quarter

    // MEASURE 23
    NOTE_B5,    //quarter
    NOTE_E6,    //quarter
    

};

uint16_t melody_dur_ms[] = {
    // ==== MEASURE 1 ====
    QUARTER_MS,
    QUARTER_MS,
    QUARTER_MS,
    QUARTER_MS,

    // ==== MEASURE 2 ====
    QUARTER_MS,
    QUARTER_MS,
    QUARTER_MS,
    QUARTER_MS,

    // ==== MEASURE 3 ====
    QUARTER_MS,
    QUARTER_MS,
    QUARTER_MS,
    QUARTER_MS,

    // ==== MEASURE 4 ====
    QUARTER_MS,
    QUARTER_MS,
    QUARTER_MS,
    QUARTER_MS,

    // ==== MEASURE 5 ====
    EIGHTH_MS,
    EIGHTH_MS,
    QUARTER_MS,
    QUARTER_MS,

    // ==== MEASURE 6 ====
    QUARTER_MS,
    QUARTER_MS,
    EIGHTH_MS,
    EIGHTH_MS,
    QUARTER_MS,

    // ==== MEASURE 7 ====
    EIGHTH_MS,
    EIGHTH_MS,
    QUARTER_MS,

    // ==== MEASURE 8 ====
    EIGHTH_MS,
    EIGHTH_MS,
    QUARTER_MS,

    // ==== MEASURE 9 ====
    EIGHTH_MS,
    EIGHTH_MS,
    EIGHTH_MS,
    EIGHTH_MS,
    QUARTER_MS,


    // cleft measure 1
    SIXTEENTH_MS,
    SIXTEENTH_MS,
    SIXTEENTH_MS,
    SIXTEENTH_MS,
    HALF_MS,


    // ==== MEASURE 10 ====
    EIGHTH_MS,
    EIGHTH_MS,
    QUARTER_MS,
    QUARTER_MS,

    // ==== MEASURE 11 ====
    QUARTER_MS,
    QUARTER_MS,
    EIGHTH_MS,
    EIGHTH_MS,
    QUARTER_MS,

    // ==== MEASURE 12 ====
    EIGHTH_MS,
    EIGHTH_MS,
    QUARTER_MS,

    // ==== MEASURE 13 ====
    EIGHTH_MS,
    EIGHTH_MS,
    QUARTER_MS,

    // ==== MEASURE 14 ====
    EIGHTH_MS,
    EIGHTH_MS,
    EIGHTH_MS,
    EIGHTH_MS,
    QUARTER_MS,

    // ==== MEASURE 15 ====
    EIGHTH_MS,
    EIGHTH_MS,
    QUARTER_MS,
    QUARTER_MS,

    // ==== MEASURE 16 ====
    QUARTER_MS,
    QUARTER_MS,
    EIGHTH_MS,
    EIGHTH_MS,
    QUARTER_MS,

    // ==== MEASURE 17 ====
    EIGHTH_MS,
    EIGHTH_MS,
    QUARTER_MS,

    // ==== MEASURE 18 ====
    EIGHTH_MS,
    EIGHTH_MS,
    QUARTER_MS,

    // ==== MEASURE 19 ====
    EIGHTH_MS,
    EIGHTH_MS,
    EIGHTH_MS,
    EIGHTH_MS,
    QUARTER_MS,

    // CLEFT MEASURE 2
    SIXTEENTH_MS,
    SIXTEENTH_MS,
    SIXTEENTH_MS,
    SIXTEENTH_MS,
    HALF_MS,

    // ==== MEASURE 20 ====
    EIGHTH_MS,
    EIGHTH_MS,
    QUARTER_MS,
    QUARTER_MS,

    // ==== MEASURE 21 ====
    EIGHTH_MS,
    EIGHTH_MS,
    QUARTER_MS,
    QUARTER_MS,

    // ==== MEASURE 22 ====
    EIGHTH_MS,
    EIGHTH_MS,
    QUARTER_MS,
    QUARTER_MS,

    // ==== MEASURE 23 ====
    QUARTER_MS,
    QUARTER_MS,
};


#define MELODY_LENGTH (sizeof(melody_freq) / sizeof(melody_freq[0]))

// ------------------- Busy-wait delay -------------------
void delay_ms(uint32_t ms)
{
    for (uint32_t i = 0; i < ms * 4000; i++) {
        __NOP();
    }
}

// ------------------- Timer Config -------------------
static Timer_ClockConfig TimerA1ClockConfig =
{
    .clockSel = GPTIMER_CLKSEL_BUSCLK_SEL_ENABLE,
    .divideRatio = GPTIMER_CLKDIV_RATIO_DIV_BY_4,
    .prescale = 0
};

static Timer_TimerConfig TimerA1TimerConfig =
{
    .period = 1000,
    .timerMode = (GPTIMER_CTRCTL_CM_DOWN | GPTIMER_CTRCTL_REPEAT_REPEAT_1)
};

static Timer_PWMConfig TimerA1PWMConfig =
{
    .index = PB4INDEX,
    .iomuxMode = (IOMUX_PINCM_PC_CONNECTED | IOMUX_MODE4),
    .ccr = 0,
    .ccpd = GPTIMER_CCPD_C0CCP0_OUTPUT,
    .ccctl = GPTIMER_CCCTL_01_COC_COMPARE,
    .octl = GPTIMER_OCTL_01_CCPO_FUNCVAL,
    .ccact = (GPTIMER_CCACT_01_CDACT_CCP_LOW | GPTIMER_CCACT_01_LACT_CCP_HIGH),
    .duty = 500
};

// ------------------- MAIN -------------------
int main(void)
{
    InitializeLaunchpad(PROJECT_CLOCK_FREQUENCY);
    InitializeTimerClock(TIMERA1_AS_GPT, &TimerA1ClockConfig);
    InitializeTimerPWM(TIMERA1_AS_GPT, &TimerA1PWMConfig);

    const uint32_t bus_div = 4u;
    const uint32_t tick_hz = PROJECT_CLOCK_FREQUENCY / bus_div;

    while (1)
    {
        // ---- PLAY THE MELODY ----
        for (uint32_t i = 0; i < MELODY_LENGTH; i++)
        {
            uint32_t freq = melody_freq[i];
            uint32_t dur  = melody_dur_ms[i];

            uint32_t period = tick_hz / freq;
            if (period < 2) period = 2;

            // Update timer period for this note
            TimerA1TimerConfig.period = period;
            InitializeTimerCompare(TIMERA1_AS_GPT, &TimerA1TimerConfig);

            // 50% duty cycle
            TimerA1PWMConfig.duty = period >> 1;
            UpdateDutyCycle(TIMERA1_AS_GPT, &TimerA1PWMConfig);

            EnableTimer(TIMERA1_AS_GPT);

            delay_ms(dur);  // <-- Quarter vs eighth handled here
        }

        // Optional delay between loops:
        // delay_ms(500);
    }
}
