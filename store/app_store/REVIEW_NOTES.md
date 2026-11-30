# Reply to App Review: Guideline 2.1, Information Needed

## A. Paste into App Store Connect → App Review Information → Notes

```
1. SCREEN RECORDING
Attached in App Review Information (Attachment). Recorded on a physical iPhone 13 Pro running the latest iOS. It starts at the Home Screen with launching the app and shows the full typical flow: How to Play, gameplay (aim, drop, merging, combos), power-ups, pause, game over and results, Collection, Daily Challenge, Shop (including buying a coin pack with a Sandbox account) and Settings.
The app has no accounts, login or user-generated content, so there is no registration, account deletion, reporting or blocking flow.

2. PURPOSE AND TARGET AUDIENCE
Fluffy Merge is a casual, single-player physics puzzle game for all ages (rated 4+). Players drop soft plush "puff" creatures into a jar; two puffs of the same kind merge into a bigger one. The goal is a high score without letting the jar overflow. It offers a relaxing, short-session puzzle that works offline with no account, no ads and no data collection, plus daily challenges and a creature collection for long-term play.

3. HOW TO ACCESS THE MAIN FEATURES
No login, credentials or sample files are needed; everything is available on first launch.
- Tap Play. Drag across the jar to aim, release to drop. Matching puffs merge.
- Power-ups (bottom bar): Sweep, Pop, Grow, Shake. Each starts with 3 free uses.
- Pause: top-left button (Resume / Restart / Home).
- Game over: keep puffs above the dotted line for ~3 seconds; results screen follows.
- Home screen: Daily (daily challenge + 7-day streak), Collection, Shop, Settings, and the cap icon for How to Play.
- Paid content: Shop > Coins tab offers three consumable coin packs (coins_500, coins_1500, coins_5000). Coins buy power-ups, jar skins and scenes in the Shop. Coins are also earned for free by playing, so no purchase is required to use any feature.

4. EXTERNAL SERVICES
- Apple In-App Purchase (StoreKit) for the optional coin packs. This is the only external service.
- No backend servers, analytics, advertising, authentication, AI or third-party data providers. The app makes no network requests of its own. Progress is stored only on the device.

5. REGIONAL DIFFERENCES
None. The app works identically in all regions. The interface is in English; prices are localized by the App Store.

6. REGULATED INDUSTRY / THIRD-PARTY MATERIAL
Not applicable. The app is not in a regulated industry. All artwork, creatures and sounds are original and generated in code for this app. The fonts (Fredoka, Nunito) are used under the SIL Open Font License; no other third-party content is included.
```

## B. Recording the video on your iPhone

**Before you record**
1. Install the **exact build you submitted** on your iPhone via **TestFlight** (App Store Connect → TestFlight → add yourself as an internal tester).
2. Update the iPhone to the **latest iOS** (Settings → General → Software Update).
3. For the purchase part: App Store Connect → Users and Access → **Sandbox → Test Accounts → +** to create a sandbox Apple ID. On the iPhone: Settings → Developer → Sandbox Apple Account → sign in. You aren't charged.
4. Add **Screen Recording** to Control Center (Settings → Control Center).
5. Delete and reinstall the app first, so the video starts from a fresh first launch.

**What to record** (about 2–3 minutes, one continuous take)
1. Start recording on the **Home Screen**, then tap the **Fluffy Merge** icon (Apple requires the video to begin with launching the app).
2. Splash screen, then the menu. Tap the **cap icon** (How to Play), scroll and tap **Got it!**
3. Tap **Play**. Drop 8–10 puffs: drag to aim, release. Show a few **merges** and a **combo**.
4. Use each power-up: **Shake** (instant), **Sweep** (confirm), **Pop** (tap a puff, confirm), **Grow** (tap a puff).
5. Tap **Pause → Resume**.
6. Keep dropping puffs on one side until the jar fills past the dotted line, so the countdown runs and the game ends. Show the **"So Fluffy!" results**, then tap **Home**.
7. Open **Daily**: the challenge card and 7-day streak. Claim if available.
8. Open **Collection** and tap a puff to show its detail card.
9. Open **Shop**:
   - Buy a power-up bundle with coins (Power-ups tab).
   - Show **Cosmetics**.
   - On the **Coins** tab, tap the **$0.99** pack and complete the **Sandbox** purchase. Show the coins increase.
10. Open **Settings**: toggle Music and Sound, open **Privacy Policy**, close it.
11. Stop recording.

**Attach it:** App Store Connect → your app → version 1.0 → **App Review Information → Attachment**, and upload the video (from Photos, AirDrop it to the Mac first). Then paste section A into **Notes** and click **Resubmit to App Review**.

## C. Also check before resubmitting
- The three coin packs (`coins_500`, `coins_1500`, `coins_5000`) are **created**, have a **review screenshot**, and are **attached to version 1.0** (version page → In-App Purchases → +). Apple listed Guideline 3.1.1 because purchases must be submitted together with the app.
- If you don't want purchases in 1.0, don't paste the paid-content line, and tell Claude: the Shop's "Coin packs are coming soon" text should then be removed before resubmitting, since Apple rejects placeholder text.
