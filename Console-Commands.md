# Ellipsis console commands

To open the console, press the `Tilde` (`~`) or `Slash` (`/`) key in the game. Type a command, then press Enter. You can reach most Ellipsis features through the menu too, so you do not need the console for normal use.

## How to read this list

The first column shows the command and what you can type after it:

- Text in `[ ]` is optional. You can leave it out, and the value after `=` is used.
- `int` is a whole number, such as `3`.
- `float` is a number that can have decimals, such as `1.5`.
- `bool` is `true` or `false`.
- `string` is text. Put it in quotes if it contains spaces.

Do not type the brackets or the words `int`, `float`, and so on. The last column shows a working example.

## Ellipsis commands

Commands that take a challenge or an enemy need its exact name.

| Challenge | Name to use |
|---|---|
| Snake | `Ellipsis.SnakeMutator` |
| SCP-173 | `Ellipsis.SCP173Challenge` |
| Extra Enemy | `Ellipsis.ExtraEnemyChallenge` |
| Don't Get Seen | `Ellipsis.DonTGetSeenChallenge` |

Enemy names: `OLGame.OLEnemyGeneric`, `OLGame.OLEnemySyphilitic`, `OLGame.OLEnemyCrawler`, `OLGame.OLEnemyHeretic`, `OLGame.OLEnemyInnerDemon`, `OLGame.OLEnemyMartha`, `OLGame.OLEnemyNickAndLaird`.

Use `cplist` to see all checkpoint names.

| function | description | usage example |
|---|---|---|
| `SavePos [Index:int=0] [Title:string]` | Saves your position and view direction under an index, with an optional title. Saved positions are kept between sessions. An existing index is overwritten. Positions only make sense on the map they were saved on. | `SavePos 1 "Big Hall"` |
| `LoadPos [Index:int=0] [Title:string]` | Teleports to a saved position. A title takes precedence over the index; the index must still be written first. | `LoadPos 0 "Big Hall"` |
| `ToggleInfiniteStamina` | Keeps running and jumping stamina full while enabled. | `ToggleInfiniteStamina` |
| `DamageHero amount:int` | Applies scripted damage using the normal damage rules. | `DamageHero 25` |
| `DefaultCamera` | Returns to first person and clears ghost/free-camera state. | `DefaultCamera` |
| `ToggleFixedCam` | Toggles a stationary camera at the current viewpoint. | `ToggleFixedCam` |
| `ToggleFreeCam` | Toggles free camera with pause. | `ToggleFreeCam` |
| `ToggleFreeCamNoPause` | Toggles live free camera; unpauses paused free camera. | `ToggleFreeCamNoPause` |
| `Toggle3rdPerson` | Toggles the following third-person camera. | `Toggle3rdPerson` |
| `ThirdPerson` | Alias for `Toggle3rdPerson`. | `ThirdPerson` |
| `BehindView` | Alias for `Toggle3rdPerson`. | `BehindView` |
| `SetCameraType NewCameraType:CameraType` | Selects `CT_FirstPerson`, `CT_FixedCam`, `CT_FreeCam`, `CT_FreeCamPause`, or `CT_ThirdPerson`. | `SetCameraType CT_ThirdPerson` |
| `toggleFullBright` | Toggles the custom full-bright effect. | `toggleFullBright` |
| `ChangeFullBrightBrightness amount:float` | Adds to brightness; clamps the result to -10 through 10. | `ChangeFullBrightBrightness 0.05` |
| `ChangeFullBrightRadius Amount:float` | Adds to light radius; clamps the result to 0 through 32768. | `ChangeFullBrightRadius 100` |
| `StartChallenge ChallengeClass:class<Mutator>` | Adds the selected challenge mutator. | `StartChallenge Ellipsis.SnakeMutator` |
| `StopChallenge ChallengeClass:class<Mutator>` | Removes the selected active challenge mutator. | `StopChallenge Ellipsis.SnakeMutator` |
| `LocationSwap [PreventPlayerSpot:bool=false]` | Moves enemies to the player and the player to an enemy's position; optionally suppresses detection briefly. | `LocationSwap true` |
| `RemoveExtraEnemies` | Removes all enemies of the Extra Enemy challenge once. The challenge stays active. | `RemoveExtraEnemies` |
| `TeleportEnemiesToPlayer` | Teleports all enemies to the player with collision briefly disabled. | `TeleportEnemiesToPlayer` |
| `ToggleKillEnemies` | Toggles continuous removal of enemies. | `ToggleKillEnemies` |
| `SpawnRandomEnemy overrideMusic:bool` | Spawns a random enemy at the camera; optionally changes the enemy music. | `SpawnRandomEnemy true` |
| `SpawnEnemyBasic EnemyClass:class<OLEnemyPawn> withVO:bool changeMusic:bool` | Spawns an enemy preset at the camera; Heretics always receive a voice. | `SpawnEnemyBasic OLGame.OLEnemyMartha false true` |
| `ToggleAIAlwaysKnowsLocation` | Toggles forced player awareness for current and future enemies; disabling resets the enemies it switched. | `ToggleAIAlwaysKnowsLocation` |
| `ToggleAIIgnorePlayer` | Toggles whether current and future enemies ignore the player; disabling resets the enemies it switched. | `ToggleAIIgnorePlayer` |
| `ToggleNoCheckpointKilling` | Toggles prevention of checkpoint-skip deaths. | `ToggleNoCheckpointKilling` |
| `ToggleCutsceneSkipping` | Toggles jumping past supported cutscenes. Each jump resets gameplay progress. | `ToggleCutsceneSkipping` |
| `CP CheckpointName:string` | Jumps to the selected checkpoint. A jump to another map takes a few seconds, and your active options come with you. Resets gameplay progress. | `CP CP_VS3_Chapel_3` |
| `ReloadCP` | Quickly respawns at the current checkpoint, including with God Mode. On Insane, resets progress and returns to the main menu. | `ReloadCP` |
| `SaveAndReload` | Reloads the current checkpoint the way Continue does. Slower than `ReloadCP`, but fully resets the world. Your active options stay. | `SaveAndReload` |
| `GoToCPFromHere offset:int` | Jumps forward or back from the current checkpoint, like `CP`. Use negative numbers to go back. After the end of the list it continues at the start. | `GoToCPFromHere 1` |
| `ToggleLoadFullMap` | Toggles full-map loading instead of normal streaming. | `ToggleLoadFullMap` |
| `ToggleUnlockAllDoors` | Unlocks and unblocks doors while enabled; disabling keeps doors as they are until `ResetDoors` or a level reload. | `ToggleUnlockAllDoors` |
| `SetGameSpeed newSpeed:float` | Sets the global game-speed multiplier. | `SetGameSpeed 1.5` |
| `StartTimer interval:float repeat:bool command:string` | Schedules a console command in game time and saves the settings; interval <= 0 stops it. | `StartTimer 5 true "KillAllEnemies"` |
| `StopTimer` | Stops the command timer. | `StopTimer` |
| `ChangeAIMusic Music:AkEvent` | Changes AI music to the supplied event. | `ChangeAIMusic VSlice_SND.OL2_MU_AI_Church.MU_AI_Church` |

## Mod menu

| function | description | usage example |
|---|---|---|
| `ToggleMenu` | Opens or hides the mod menu. | `ToggleMenu` |

## Commands from the game itself

These are the developers' own test commands, which Ellipsis makes available. Many of them are only useful for testing, and some may do nothing in the finished game. If a command appears in both lists (for example `CP` or `ToggleFreeCam`), the Ellipsis version from the list above is the one that runs.

**Careful:** `DeleteAllSaves`, `ResetProfileProgression`, `SetFinishedGame`, `SetLastCheckpointId`, `SetLastCheckpointName`, and `LoseAllProfileRecordingMoment` change or delete your saves and progress permanently.

| function | description | usage example |
|---|---|---|
| `ToggleCheats` | Toggles the game's cheat commands. | `ToggleCheats` |
| `ToggleGamepadCheats` | Toggles gamepad cheat shortcuts; enables cheats if needed. | `ToggleGamepadCheats` |
| `ViewWireframe` | Enables wireframe rendering. | `ViewWireframe` |
| `ViewUnlit` | Enables unlit rendering. | `ViewUnlit` |
| `ViewLit` | Restores normal lit rendering. | `ViewLit` |
| `ViewDetailLighting` | Enables detail-lighting rendering. | `ViewDetailLighting` |
| `ViewShaderComplexity` | Displays shader-complexity rendering. | `ViewShaderComplexity` |
| `CycleCollisionView` | Toggles the nonzero-extent collision view. | `CycleCollisionView` |
| `TakeScreenshot` | Takes an engine screenshot. | `TakeScreenshot` |
| `God` | Toggles God Mode. | `God` |
| `KillAll aClass:class<Actor>` | Destroys actors of the supplied class. | `KillAll OLGame.OLEnemyPawn` |
| `DeleteAllSaves` | Deletes game saves. | `DeleteAllSaves` |
| `SaveAllCheckpoints` | Developer command for saving all checkpoints. | `SaveAllCheckpoints` |
| `DebugGameplay` | Toggles gameplay debugging. | `DebugGameplay` |
| `DebugSoundEnvironment [Filter:string]` | Shows sound-environment debugging, optionally filtered. | `DebugSoundEnvironment <Filter>` |
| `DumpKismetLog [Filter:string]` | Dumps the Kismet log, optionally filtered. | `DumpKismetLog <Filter>` |
| `DebugLineChecks` | Toggles line-check debugging. | `DebugLineChecks` |
| `DebugCamera` | Toggles camera debug information. | `DebugCamera` |
| `DebugKismet [Filter:string]` | Cycles Kismet debug pages or updates the filter. | `DebugKismet <Filter>` |
| `DebugTrajectory` | Toggles trajectory debugging and clears previous points. | `DebugTrajectory` |
| `ShowPrecomputedLightVolumes` | Toggles precomputed light-volume visualization. | `ShowPrecomputedLightVolumes` |
| `DebugSoundMeter` | Toggles the audio-level meter. | `DebugSoundMeter` |
| `DebugClearance` | Toggles clearance-check debugging. | `DebugClearance` |
| `DebugInvestigation` | Toggles enemy-investigation debugging. | `DebugInvestigation` |
| `DebugAIAnims` | Toggles enemy-animation debugging. | `DebugAIAnims` |
| `SlowStreaming` | Toggles simulated slow level streaming. | `SlowStreaming` |
| `DebugAIConfig` | Toggles AI-configuration debugging. | `DebugAIConfig` |
| `DebugGameState` | Toggles game-state debugging. | `DebugGameState` |
| `DebugVO` | Toggles voice-over debugging. | `DebugVO` |
| `LogSoundEvents` | Developer command for logging sound events. | `LogSoundEvents` |
| `DebugSubtitles` | Toggles subtitle debugging. | `DebugSubtitles` |
| `ShowStatLevels` | Toggles level-streaming statistics. | `ShowStatLevels` |
| `ShowPaths` | Toggles navigation-path visualization. | `ShowPaths` |
| `ShowCollisions` | Toggles collision visualization. | `ShowCollisions` |
| `ShowPerformance` | Toggles FPS, frame-time, and hitch statistics. | `ShowPerformance` |
| `ShowOLProfiler` | Invokes the Outlast profiler. | `ShowOLProfiler` |
| `ShowHeroDebug` | Toggles player debug information. | `ShowHeroDebug` |
| `DebugAI` | Toggles AI debug information and selects the closest AI. | `DebugAI` |
| `BadFPS [slowdown:float]` | Toggles simulated low frame rate or changes its slowdown factor. | `BadFPS 1` |
| `Spike [spike:float]` | Schedules one performance spike; default factor is 10. | `Spike 10` |
| `AutoSpike [spike:float] [delay:float]` | Toggles repeated spikes; defaults are factor 10 and delay 2 seconds. | `AutoSpike 10 2` |
| `ToggleFreeCam` | Toggles paused free camera and exits Ghost. | `ToggleFreeCam` |
| `ToggleFreeCamNoPause` | Toggles live free camera or unpauses it; exits Ghost. | `ToggleFreeCamNoPause` |
| `ToggleFixedCam` | Toggles fixed camera, exits Ghost, and releases free-camera pause. | `ToggleFixedCam` |
| `TeleportToFreeCam` | Teleports the player to the free/fixed camera and returns to first person. | `TeleportToFreeCam` |
| `SingleFrame` | Advances a paused game by one frame. | `SingleFrame` |
| `NormalGameSpeed` | Restores game speed to 1.0. | `NormalGameSpeed` |
| `SlowerGameSpeed` | Steps down through predefined speeds, to a minimum of 0.1. | `SlowerGameSpeed` |
| `FasterGameSpeed` | Steps up through predefined speeds, to a maximum of 10. | `FasterGameSpeed` |
| `Ghost` | Toggles ghost movement through geometry and unpauses. | `Ghost` |
| `RechargeNightVision` | Adds up to four batteries without exceeding capacity. | `RechargeNightVision` |
| `AddBandage` | Adds one bandage if capacity allows. | `AddBandage` |
| `ForceHeroSkin type:int subType:int` | Forces a player skin variant. | `ForceHeroSkin 0 0` |
| `ResetBandageTime` | Resets the bandage timing state. | `ResetBandageTime` |
| `GetAllRecordingMoments` | Grants all recording moments. | `GetAllRecordingMoments` |
| `GetRecordingMoment moment:string` | Grants a named recording moment. | `GetRecordingMoment <MomentName>` |
| `LoseRecordingMoment moment:string` | Removes a named recording moment. | `LoseRecordingMoment <MomentName>` |
| `LoseAllProfileRecordingMoment` | Removes all recording moments from the profile. | `LoseAllProfileRecordingMoment` |
| `ToggleUnlimitedBatteries` | Toggles unlimited night-vision batteries. | `ToggleUnlimitedBatteries` |
| `KillFade` | Removes the current camera fade. | `KillFade` |
| `Checkpoint CPName:string` | Loads a checkpoint without saving to disk. | `Checkpoint <CheckpointName>` |
| `cp CPName:string` | Same as `Checkpoint`; Ellipsis' `CP` overrides the usual console call. | `cp <CheckpointName>` |
| `cplist` | Lists checkpoint names. | `cplist` |
| `ApplyCP CPName:string` | Applies the named checkpoint through the native checkpoint command. | `ApplyCP <CheckpointName>` |
| `GiveItem ItemName:string` | Grants a named item. | `GiveItem <ItemName>` |
| `LoseBandages` | Removes bandages. | `LoseBandages` |
| `SaveGame Filename:string` | Writes a debug save using the supplied filename. | `SaveGame ExampleSave` |
| `LoadGame Filename:string` | Loads a debug save using the supplied filename. | `LoadGame ExampleSave` |
| `SetGamma newGamma:float` | Sets gamma. | `SetGamma 2.2` |
| `GammaUp` | Increases gamma. | `GammaUp` |
| `GammaDown` | Decreases gamma. | `GammaDown` |
| `ResetDoors` | Resets doors. | `ResetDoors` |
| `ResetPushables` | Resets pushable objects. | `ResetPushables` |
| `ResetWorldState` | Resets world objects to their initial state. | `ResetWorldState` |
| `ResetWorldToSavedState` | Restores world objects to their saved state. | `ResetWorldToSavedState` |
| `ResetTutorials` | Resets tutorial state. | `ResetTutorials` |
| `InflictDamage [amount:float]` | Applies damage of the game's debug damage type. | `InflictDamage 25` |
| `MakeNoise [NoiseAmount:float]` | Emits player noise with the supplied strength. | `MakeNoise 1` |
| `SetVolumeThreshold NewThreshold:float` | Sets the debug audio-volume threshold. | `SetVolumeThreshold 0.5` |
| `ToggleMute` | Toggles muted audio. | `ToggleMute` |
| `AILogs [NumLines:int]` | Displays recent AI log lines. | `AILogs 20` |
| `AIEvents [NumLines:int]` | Displays recent AI events. | `AIEvents 20` |
| `SuppressAllMessages` | Toggles suppression of on-screen messages. | `SuppressAllMessages` |
| `TogglePhysicsMode` | Toggles simplified physics. | `TogglePhysicsMode` |
| `ToggleHeroInclusionForSimplifiedPhysics` | Toggles whether simplified physics includes the player. | `ToggleHeroInclusionForSimplifiedPhysics` |
| `NewPhysics` | Enables the newer physics mode for player and enemies. | `NewPhysics` |
| `OldPhysics` | Enables the older physics mode for player and enemies. | `OldPhysics` |
| `NewHeroPhysics` | Enables newer player physics. | `NewHeroPhysics` |
| `OldHeroPhysics` | Enables older player physics. | `OldHeroPhysics` |
| `NewBotPhysics` | Enables newer enemy physics. | `NewBotPhysics` |
| `OldBotPhysics` | Enables older enemy physics. | `OldBotPhysics` |
| `DebugPerception` | Toggles AI-perception debugging. | `DebugPerception` |
| `DebugPhysMaterials` | Toggles physical-material debugging. | `DebugPhysMaterials` |
| `DumpGS` | Dumps the current game-state list. | `DumpGS` |
| `ActivateGS gsName:name` | Activates a named game-state entry. | `ActivateGS <GameStateName>` |
| `DeactivateGS gsName:name` | Deactivates a named game-state entry. | `DeactivateGS <GameStateName>` |
| `ResetGS` | Resets game-state entries. | `ResetGS` |
| `DebugClosestAI` | Selects the closest AI for debugging. | `DebugClosestAI` |
| `OutlastPause` | Toggles pause. | `OutlastPause` |
| `SetFinishedGame hasFinishedGame:bool hasFinishedDLC:bool` | Updates the profile's game/DLC completion flags. | `SetFinishedGame true false` |
| `SetLastCheckpointId index:int` | Updates the profile's last checkpoint by index. | `SetLastCheckpointId 0` |
| `SetLastCheckpointName cpName:string` | Updates the profile's last checkpoint by name. | `SetLastCheckpointName <CheckpointName>` |
| `ResetProfileProgression` | Clears checkpoint progression and completion flags. | `ResetProfileProgression` |
| `ReloadSoundBanks bFrenchVO:bool` | Reloads sound banks with the requested French-voice setting. | `ReloadSoundBanks false` |
| `SetLanguage LanguageCode:string` | Changes the game language using an engine language code. | `SetLanguage <LanguageCode>` |
| `KillAllEnemies` | Destroys all enemies and performs the game's cleanup. | `KillAllEnemies` |
| `KillAllEnemiesButSelected` | Destroys enemies except the currently selected debug AI. | `KillAllEnemiesButSelected` |
| `KillSelectedEnemy` | Destroys the currently selected debug enemy. | `KillSelectedEnemy` |
| `SetAIVerbosity NewVerbosity:int` | Sets AI logging verbosity. | `SetAIVerbosity 1` |
| `TryGeneratePath PosX:float PosY:float PosZ:float [bTight:bool=false] [BufferDist:float=30.0]` | Asks the selected debug AI to path to world coordinates; `bTight` is unused in this implementation. | `TryGeneratePath 100 200 300 false 30` |
| `ToggleCharacterPhysicDebug` | Toggles character physics-volume visualization. | `ToggleCharacterPhysicDebug` |
| `IncrementDifficultyMode` | Increases difficulty mode. | `IncrementDifficultyMode` |
| `DecrementDifficultyMode` | Decreases difficulty mode. | `DecrementDifficultyMode` |
| `IncrementDifficultyModeModifier` | Increases the difficulty modifier. | `IncrementDifficultyModeModifier` |
| `DecrementDifficultyModeModifier` | Decreases the difficulty modifier. | `DecrementDifficultyModeModifier` |
| `ForceHandsCrucifixion` | Forces the crucifixion hand state. | `ForceHandsCrucifixion` |
| `FakeControllerDisconnected bDelayedPause:bool` | Simulates controller disconnection, optionally with delayed pause. | `FakeControllerDisconnected true` |
| `TriggerNotDownloadScreen` | Triggers the incomplete-download screen. | `TriggerNotDownloadScreen` |
| `ToggleGameFullyDownloaded` | Toggles the simulated fully-downloaded state. | `ToggleGameFullyDownloaded` |
| `IsFakeNotFullyDownloaded` | Queries the simulated incomplete-download state; returns a boolean. | `IsFakeNotFullyDownloaded` |
| `ResetTutorialReminderTimers` | Resets tutorial reminder timers. | `ResetTutorialReminderTimers` |
| `DingoTest` | Runs a Dingo-platform test hook. | `DingoTest` |
| `FakeDingoRecordingRight` | Simulates Dingo recording permission. | `FakeDingoRecordingRight` |
| `ClearAllDingoRecordings` | Clears Dingo-platform recordings. | `ClearAllDingoRecordings` |
| `ToggleFakeRecordingWriteFailure` | Toggles simulated recording write failures. | `ToggleFakeRecordingWriteFailure` |
| `ToggleFakeRecordingReadFailure` | Toggles simulated recording read failures. | `ToggleFakeRecordingReadFailure` |
| `ToggleFakeLongSubtitles` | Toggles artificially long subtitles for testing. | `ToggleFakeLongSubtitles` |
