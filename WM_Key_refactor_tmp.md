### WM_Key（）改动

~~~c
/* 弹窗关闭原因 */
typedef enum
{
    POPUP_CLOSE_BY_CONFIRM = 0,   // 用户确认关闭
    POPUP_CLOSE_BY_CANCEL,        // 用户取消/返回关闭
    POPUP_CLOSE_BY_TIMEOUT,       // 超时自动关闭
    POPUP_CLOSE_BY_PREEMPT,       // 被高优先级弹窗抢占关闭
    POPUP_CLOSE_BY_FORCE,         // 被流程或接口强制关闭
    POPUP_CLOSE_BY_STARTSTOP      // 启停键关闭
} POPUP_CLOSE_REASON_E;

//关闭弹窗的信息
/* 关闭时会反复用到的上下文 */
typedef struct
{
    WM_HWIN hWin;                    // 当前弹窗句柄
    my_popup_win_t *ptPopup;         // 当前运行中的弹窗对象
    uint8 popupId;                   // 当前弹窗ID
    pPwProc fnCallback;              // 当前弹窗关闭回调
} POPUP_CLOSE_CONTEXT_T;

//保存关闭弹窗的信息

/*! \brief     保存关闭弹窗的上下文信息 */
static void PopupWin_SaveCloseContext(POPUP_CLOSE_CONTEXT_T *ptCtx, WM_HWIN hWin)
{
    if (ptCtx == NULL)
    {
        return;   // 防止空指针
    }

    ptCtx->hWin = hWin;                                       // 保存当前窗口句柄
    ptCtx->ptPopup = &s_astMyPopupWin[s_ucRunningIndex];      // 取当前运行中的弹窗槽位
    ptCtx->popupId = s_astMyPopupWin[s_ucRunningIndex].ucId;  // 当前弹窗ID
    ptCtx->fnCallback = s_astMyPopupWin[s_ucRunningIndex].fnPwProc; // 当前关闭回调
}

/*! \brief     删除当前弹窗窗口 */
static void PopupWin_DeleteCurrentWindow(POPUP_CLOSE_CONTEXT_T *ptCtx)
{
    WM_DeleteWindow(ptCtx->hWin);   // 删除弹窗窗口
    GUI_Delay(10);               
}

/*! \brief     更新弹窗状态和优先级 */
static void PopupWin_UpdatePoupState(POPUP_CLOSE_CONTEXT_T *ptCtx, uint8 nextState, uint8 clearPrio)
{
    s_ucMyPopupWinFlag = NONE_MY_POPUP_WIN;   // 当前无弹窗运行
    ptCtx->ptPopup->ucState = nextState;      // 更新弹窗状态位

    if (clearPrio)
    {
        ptCtx->ptPopup->ucPrio = 0;           // 需要时清优先级
    }
}

/*! \brief     更新弹窗计数及相关标记 */
static void PopupWin_UpdateCounter(uint8 refreshRamp)
{
    SetPopupCntReduce();                      // 统一减少弹窗计数

    if (0 == GetPopupCnt())
    {
        if (refreshRamp)
        {
            RefreshRampPopup();              // 如果需要更新延时升压倒计时
        }

        SetBeerFlag(0);                      // 无弹窗时关闭蜂鸣器
        SetEventFlag(0);                     // 无弹窗时清事件标记
    }
}

/*! \brief     调用弹窗关闭回调函数 */
static void PopupWin_InvokeCallback(POPUP_CLOSE_CONTEXT_T *ptCtx, uint8 result)
{
    if (ptCtx->fnCallback != NULL)
    {
        ptCtx->fnCallback(result);           // 回调业务层：1确认，0取消
    }
}

/*! \brief     恢复弹窗关闭后的焦点 */
static void PopupWin_RestoreFocus(void)
{
#if MY_POPUP_WIN_TYPE == 0
    WM_SetFocus(s_hCurFocusWin);             // 恢复到弹窗前的焦点窗口
#else
    WM_SetFocus(get_focus_win_handle());
#endif
}

/*! \brief     按条件清除页面显示状态 */
static void PopupWin_ClearAshshowIfNeeded(void)
{
    if (1 == Get_Del_My_Popup_Win())
    {
        SettingPage_ASHSHOW_OFF();           // 保留你当前的页面显示清理逻辑
        AlarmPage_ASHSHOW_OFF();
        AdvanceSettingPage_ASHSHOW_OFF();
        Set_Del_My_Popup_Win(0);
    }
}

/*! \brief     按条件通知Wifi页面刷新 */
static void PopupWin_NotifyWifiIfNeeded(void)
{
    if ((GetWifiPageHandle() > 0) && (0 == isHAVE_MY_POPUP_WIN()))
    {
        WM_SendMessageNoPara(GetSettingPageHandle(), WM_USER + 3); // 保留原 Wifi 通知
    }
}

/*! \brief     标记报警弹窗已处理 */
static void PopupWin_MarkAlarmHandled(POPUP_CLOSE_CONTEXT_T *ptCtx)
{
    AlarmPopupMarkHandledByPopupId(ptCtx->popupId);  // 通知 Alarm 模块：该报警弹窗已处理
}


~~~

### 各个场景使用拆分

~~~c
//各个关闭场景拆分
/*! \brief     ENTER键关闭弹窗处理 */
static void PopupWin_CloseForEnterKey(WM_HWIN hWin)
{
    POPUP_CLOSE_CONTEXT_T tCtx;

    PopupWin_SaveCloseContext(&tCtx, hWin);              // 构建当前关闭上下文
    PopupWin_DeleteCurrentWindow(&tCtx);                  // 删除当前弹窗
    PopupWin_UpdatePoupState(&tCtx, MY_POPUP_WIN_IDLE, 1); // 确认关闭后进入 IDLE，并清优先级
    PopupWin_UpdateCounter(1);                            // 保留原 ENTER 的 RefreshRampPopup 行为
    PopupWin_MarkAlarmHandled(&tCtx);                     // 报警弹窗按已处理记账
    PopupWin_InvokeCallback(&tCtx, 1);                   // 业务回调：确认
    PopupWin_RestoreFocus();                              // 恢复焦点
    PopupWin_ClearAshshowIfNeeded();                      // 处理页面显示残留
    PopupWin_NotifyWifiIfNeeded();                        // 必要时通知 Wifi 页面
}

/*! \brief     RETURN键关闭弹窗处理 */
static void PopupWin_CloseForReturnKey(WM_HWIN hWin)
{
    POPUP_CLOSE_CONTEXT_T tCtx;

    PopupWin_SaveCloseContext(&tCtx, hWin);              // 保存当前关闭弹窗信息
    PopupWin_DeleteCurrentWindow(&tCtx);                  // 删除当前弹窗
    PopupWin_UpdatePoupState(&tCtx, MY_POPUP_WIN_IDLE, 1); // 返回关闭后进入 IDLE，并清优先级
    PopupWin_UpdateCounter(0);                            // RETURN 原逻辑不刷新 Ramp
    PopupWin_InvokeCallback(&tCtx, 0);                   // 业务回调：取消
    PopupWin_RestoreFocus();                              // 恢复焦点
    PopupWin_ClearAshshowIfNeeded();                      // 处理页面显示残留
    PopupWin_NotifyWifiIfNeeded();                        // 必要时通知 Wifi 页面
}

/*! \brief     高优先级弹窗抢占关闭处理 */
static void PopupWin_CloseForPreempt(WM_HWIN hWin)
{
    POPUP_CLOSE_CONTEXT_T tCtx;

    PopupWin_SaveCloseContext(&tCtx, hWin);              // 保存当前关闭弹窗信息
    PopupWin_DeleteCurrentWindow(&tCtx);                  // 删除当前弹窗
    PopupWin_UpdatePoupState(&tCtx, MY_POPUP_WIN_READY, 0); // 被高优先级弹窗抢占时，当前槽位回到 READY
    PopupWin_UpdateCounter(0);                            // 抢占关闭不刷新 Ramp
    PopupWin_RestoreFocus();                              // 恢复焦点给即将显示的更高优先级窗口
}

/*! \brief     超时关闭弹窗处理 */
static void PopupWin_CloseForTimeout(WM_HWIN hWin)
{
    POPUP_CLOSE_CONTEXT_T tCtx;

    PopupWin_SaveCloseContext(&tCtx, hWin);              // 保存当前关闭弹窗信息
    PopupWin_DeleteCurrentWindow(&tCtx);                  // 删除当前弹窗
    PopupWin_UpdatePoupState(&tCtx, MY_POPUP_WIN_IDLE, 1); // 超时后进入 IDLE，并清优先级
    PopupWin_UpdateCounter(0);                            // 超时关闭不刷新 Ramp
    PopupWin_InvokeCallback(&tCtx, 0);                   // 这里按“非确认”处理
    PopupWin_RestoreFocus();                              // 恢复焦点
    PopupWin_ClearAshshowIfNeeded();                      // 处理页面显示残留
    PopupWin_NotifyWifiIfNeeded();                        // 必要时通知 Wifi 页面
}

/*! \brief     强制关闭弹窗处理 */
static void PopupWin_CloseForForce(WM_HWIN hWin)
{
    POPUP_CLOSE_CONTEXT_T tCtx;

    PopupWin_SaveCloseContext(&tCtx, hWin);              // 保存当前关闭弹窗信息
    PopupWin_DeleteCurrentWindow(&tCtx);                  // 删除当前弹窗
    PopupWin_UpdatePoupState(&tCtx, MY_POPUP_WIN_IDLE, 1); // 强制关闭后进入 IDLE
    PopupWin_UpdateCounter(0);                            // 强制关闭不刷新 Ramp
    PopupWin_InvokeCallback(&tCtx, 0);                   // 强制关闭按“非确认”处理
    PopupWin_ClearAshshowIfNeeded();                      // 处理页面显示残留
    PopupWin_NotifyWifiIfNeeded();                        // 必要时通知 Wifi 页面
}

/*! \brief     STARTSTOP键关闭弹窗处理 */
static void PopupWin_CloseForStartStopKey(WM_HWIN hWin)
{
    POPUP_CLOSE_CONTEXT_T tCtx;

    PopupWin_SaveCloseContext(&tCtx, hWin);              // 保存当前关闭弹窗信息
    PopupWin_DeleteCurrentWindow(&tCtx);                  // 删除当前弹窗
    PopupWin_UpdatePoupState(&tCtx, MY_POPUP_WIN_IDLE, 1); // 启停键关闭后进入 IDLE
    PopupWin_UpdateCounter(0);                            // STARTSTOP 原逻辑不刷新 Ramp
    PopupWin_MarkAlarmHandled(&tCtx);                     // 保留你原代码中 STARTSTOP 的报警处理逻辑
    PopupWin_InvokeCallback(&tCtx, 0);                   // 启停键不按确认成功处理
    BackMainPage();                                       // 保留原有返回主界面逻辑
}

~~~

