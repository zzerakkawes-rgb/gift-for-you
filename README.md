# gift-for-you<!DOCTYPE html>
<html lang="ckb" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>دیارییەک بۆ تۆ</title>
  <style>
    * {
      box-sizing: border-box;
      user-select: none;
      -webkit-user-select: none;
      -webkit-tap-highlight-color: transparent;
    }

    body {
      margin: 0;
      min-height: 100dvh;
      font-family: system-ui, -apple-system, "Segoe UI", sans-serif;
      background: #fff9fa;
      color: #2d2226;
      overflow: hidden;
      position: relative;
    }

    /* سندوقی سەرەکی سەرەوە */
    .top-box {
      position: relative;
      z-index: 10;
      width: calc(100% - 24px);
      max-width: 430px;
      margin: 14px auto 0;
      background: #ffeef2;
      border: 2.5px solid #2d2226;
      border-radius: 14px;
      padding: 12px 14px 16px;
      box-shadow: 4px 4px 0 #2d2226;
    }

    .win-bar {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 14px;
    }

    .win-controls {
      display: flex;
      gap: 6px;
    }

    .win-btn {
      width: 28px;
      height: 24px;
      border-radius: 6px;
      border: 2px solid #2d2226;
      background: #ffd6e0;
      color: #2d2226;
      font-weight: 800;
      font-size: 0.85rem;
      display: grid;
      place-items: center;
      cursor: pointer;
      padding: 0;
      box-shadow: 1.5px 1.5px 0 #2d2226;
    }

    .win-btn.close {
      background: #ff8fa3;
      color: #fff;
    }

    .win-title {
      font-weight: 800;
      font-size: 0.95rem;
      color: #3b262d;
    }

    .status-text {
      text-align: center;
      font-size: 1.05rem;
      font-weight: 700;
      margin-bottom: 12px;
