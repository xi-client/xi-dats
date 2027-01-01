# Effect timelines and commands (chunk type 0x07)

<!-- xidats:generated:begin info -->
| Information | Notes |
|---|---|
| **Files** | 28875 files under 36678 file IDs, from 0 to 109443 (see the [catalogue](../Catalog/README.md)) |
| **Size range** | 160 to 15495456 bytes |
| **Chunks** | 292317 |
<!-- xidats:generated:end info -->

## What it is

This chunk is a timed command list for effects, actor motion, cameras, sound, weather, and scene changes.
A scheduler task runs commands as their waits expire and can start child timelines.
The client loads timelines with resource DATs; actor actions and zone effects start their tasks.
Commands refer to [generators](Chunk_05.md), [cameras](Chunk_06.md), [sounds](Chunk_3D.md), [paths](Chunk_3E.md), and [afterimage motion](Chunk_54.md).

## Layout

All integers are little-endian; floats are IEEE 754 binary32.
Offsets start at the payload, after the shared 16-byte [resource header](../Basics/ResourceContainer.md).

```cpp
#include <stdint.h>
#pragma pack(push, 1)
struct AttachmentHeader {
    uint32_t placement;       // +0x00
    uint32_t storedValue;     // +0x04
    uint32_t firstReference;  // +0x08
    uint32_t secondReference; // +0x0C
};
struct TimelineHeader {
    AttachmentHeader attachment; // +0x00
    uint32_t initOffset;          // +0x10
    uint32_t commandOffset;       // +0x14
    uint32_t endOffset;           // +0x18
    int32_t storedExtent;         // +0x1C
};
struct ListTag {
    uint32_t control;             // +0x00
};
struct Command {
    uint32_t control;             // +0x00
    int16_t wait;                 // +0x04
    int16_t duration;             // +0x06
    // Opcode-specific arguments follow, through encoded record length.
};
struct StartEffectGeneratorCommand {
    Command header;            // +0x00
    uint32_t resourceTag; // +0x08
    uint32_t resourceCache; // +0x0C
};

struct StartChildTimelineCommand {
    Command header;            // +0x00
    uint32_t resourceTag; // +0x08
    uint32_t resourceCache; // +0x0C
};

struct StartCameraTransitionCommand {
    Command header;            // +0x00
    uint32_t resourceTag; // +0x08
    uint32_t resourceCache; // +0x0C
    uint8_t stored10[8]; // +0x10
};

struct PlayFirstActorMotionCommand {
    Command header;            // +0x00
    uint32_t resourceTag; // +0x08
    uint32_t resourceCache; // +0x0C
    float weight; // +0x10
    float speed; // +0x14
    uint16_t blendIn; // +0x18
    uint16_t layerExit; // +0x1A
    uint32_t motionParameters; // +0x1C
    int32_t soundSlot; // +0x20
    uint8_t stored24[4]; // +0x24
};

struct PlaySecondActorMotionCommand {
    Command header;            // +0x00
    uint32_t resourceTag; // +0x08
    uint32_t resourceCache; // +0x0C
    float weight; // +0x10
    float speed; // +0x14
    uint16_t blendIn; // +0x18
    uint16_t layerExit; // +0x1A
    uint32_t motionParameters; // +0x1C
    int32_t soundSlot; // +0x20
};

struct StartMasterActorTimelineWithActorsExchangedCommand {
    Command header;            // +0x00
    uint32_t resourceTag; // +0x08
    uint32_t resourceCache; // +0x0C
};

struct PlaySoundAtFirstActorCommand {
    Command header;            // +0x00
    uint32_t resourceTag; // +0x08
    uint32_t resourceCache; // +0x0C
    uint32_t soundFlags; // +0x10
    float farDistance; // +0x14
    float nearDistance; // +0x18
    uint8_t stored1C[4]; // +0x1C
};

struct PlaySoundAtSecondActorCommand {
    Command header;            // +0x00
    uint32_t resourceTag; // +0x08
    uint32_t resourceCache; // +0x0C
    uint32_t soundFlags; // +0x10
    float farDistance; // +0x14
    float nearDistance; // +0x18
    uint8_t stored1C[4]; // +0x1C
};

struct SlideDoorCommand {
    Command header;            // +0x00
    float endpoint[3]; // +0x08
    uint32_t arrayIndex; // +0x14
};

struct RotateDoorCommand {
    Command header;            // +0x00
    float endpoint[3]; // +0x08
    uint32_t arrayIndex; // +0x14
};

struct FadeScreenTrailCommand {
    Command header;            // +0x00
    uint32_t targetColor; // +0x08
    float targetScale; // +0x0C
    uint8_t stored10[4]; // +0x10
};

struct FadeSceneTextureTintCommand {
    Command header;            // +0x00
    uint8_t color[4]; // +0x08
};

struct FirstActorApproachesSecondCommand {
    Command header;            // +0x00
    float speed; // +0x08
};

struct FirstActorJumpsBackwardCommand {
    Command header;            // +0x00
    float speed; // +0x08
};

struct SecondActorApproachesFirstCommand {
    Command header;            // +0x00
    float speed; // +0x08
};

struct SecondActorJumpsBackwardCommand {
    Command header;            // +0x00
    float speed; // +0x08
};

struct InvokeActorMagicActionCommand {
    Command header;            // +0x00
    uint32_t actionIndex; // +0x08
};

struct FindOrCreateNamedActorAndPlaceItCommand {
    Command header;            // +0x00
    char actorName[16]; // +0x08
    float position[3]; // +0x18
    float yaw; // +0x24
    int32_t characterNumber; // +0x28
};

struct BindFirstActorByNameCommand {
    Command header;            // +0x00
    char actorName[]; // +0x08
};

struct BindSecondActorByNameCommand {
    Command header;            // +0x00
    char actorName[]; // +0x08
};

struct StopGeneratorCommand {
    Command header;            // +0x00
    uint32_t resourceTag; // +0x08
    uint32_t resourceCache; // +0x0C
};

struct PlayDamageMotionSelectedByBattleDamageTierCommand {
    Command header;            // +0x00
    float weight; // +0x08
    float speed; // +0x0C
    int32_t loopCount; // +0x10
    float blendIn; // +0x14
    float returnToIdle; // +0x18
    int32_t direction; // +0x1C
    uint8_t stored20[4]; // +0x20
};

struct PlayBattleSelectedDamageMotionOnPeerCommand {
    Command header;            // +0x00
    float weight; // +0x08
    float speed; // +0x0C
    int32_t loopCount; // +0x10
    float blendIn; // +0x14
    float returnToIdle; // +0x18
    int32_t direction; // +0x1C
    uint8_t stored20[4]; // +0x20
};

struct DriveFirstActorAlongPathCommand {
    Command header;            // +0x00
    uint32_t resourceTag; // +0x08
    uint32_t resourceCache; // +0x0C
    uint32_t pathFlags; // +0x10
    uint32_t pathSelector; // +0x14
    float yawOffset; // +0x18
    uint32_t stored; // +0x1C
    uint32_t curveCache; // +0x20
};

struct DriveSecondActorAlongPathCommand {
    Command header;            // +0x00
    uint32_t resourceTag; // +0x08
    uint32_t resourceCache; // +0x0C
    uint32_t pathFlags; // +0x10
    uint32_t pathSelector; // +0x14
    float yawOffset; // +0x18
    uint32_t stored; // +0x1C
    uint32_t curveCache; // +0x20
    uint8_t stored24[4]; // +0x24
};

struct SelectAndPlaySystemMotionCommand {
    Command header;            // +0x00
    float blendIn; // +0x08
};

struct FadeFirstActorColorCommand {
    Command header;            // +0x00
    uint32_t targetColor; // +0x08
    uint8_t stored0C[4]; // +0x0C
};

struct FadeSecondActorColorCommand {
    Command header;            // +0x00
    uint32_t targetColor; // +0x08
    uint8_t stored0C[4]; // +0x0C
};

struct StartAfterimageTrailCommand {
    Command header;            // +0x00
    uint32_t resourceTag; // +0x08
    uint32_t storedSelection; // +0x0C
    uint8_t firstColor[4]; // +0x10
    uint8_t secondColor[4]; // +0x14
    float firstFade[4]; // +0x18
    float secondFade[4]; // +0x28
    float firstPull; // +0x38
    float secondPull; // +0x3C
    float fadeDelay; // +0x40
    int32_t distortion; // +0x44
    float distortionOffset[3]; // +0x48
    uint16_t storedCheck; // +0x54
    uint16_t playbackPercent; // +0x56
};

struct RetireGeneratorClonesCommand {
    Command header;            // +0x00
    uint32_t resourceTag; // +0x08
    uint32_t resourceCache; // +0x0C
};

struct StartChildTimelineForEachBattleTargetCommand {
    Command header;            // +0x00
    uint32_t resourceTag; // +0x08
    uint32_t resourceCache; // +0x0C
};

struct StartRetainedChildTimelineCommand {
    Command header;            // +0x00
    uint32_t resourceTag; // +0x08
    uint32_t resourceCache; // +0x0C
};

struct StartActorResourceChildTimelineCommand {
    Command header;            // +0x00
    uint32_t resourceTag; // +0x08
    uint32_t resourceCache; // +0x0C
};

struct StopGeneratorWithEndGeneratorCommand {
    Command header;            // +0x00
    uint32_t resourceTag; // +0x08
    uint32_t resourceCache; // +0x0C
    uint32_t endGeneratorTag; // +0x10
    uint32_t endCache; // +0x14
    uint8_t stored18[4]; // +0x18
};

struct DriveFirstEnvironmentMapControlCommand {
    Command header;            // +0x00
    uint32_t resourceTag; // +0x08
    uint32_t resourceCache; // +0x0C
};

struct DriveSecondEnvironmentMapControlCommand {
    Command header;            // +0x00
    uint32_t resourceTag; // +0x08
    uint32_t resourceCache; // +0x0C
};

struct FadeTextureUOffsetCommand {
    Command header;            // +0x00
    float targetOffset; // +0x08
    uint8_t stored0C[4]; // +0x0C
};

struct FadeTextureUOffsetOnPeerCommand {
    Command header;            // +0x00
    float targetOffset; // +0x08
    uint8_t stored0C[4]; // +0x0C
};

struct FadeTextureVOffsetCommand {
    Command header;            // +0x00
    float targetOffset; // +0x08
    uint8_t stored0C[4]; // +0x0C
};

struct FadeTextureVOffsetOnPeerCommand {
    Command header;            // +0x00
    float targetOffset; // +0x08
    uint8_t stored0C[4]; // +0x0C
};

struct FadeGeneratedElementColorCommand {
    Command header;            // +0x00
    uint32_t targetColor; // +0x08
    uint8_t stored0C[4]; // +0x0C
};

struct FadeGeneratedElementColorOnPeerCommand {
    Command header;            // +0x00
    uint32_t targetColor; // +0x08
    uint8_t stored0C[4]; // +0x0C
};

struct RampGeneratedElementValueCommand {
    Command header;            // +0x00
    float targetValue; // +0x08
    uint8_t stored0C[4]; // +0x0C
};

struct RampGeneratedElementValueOnPeerCommand {
    Command header;            // +0x00
    float targetValue; // +0x08
    uint8_t stored0C[4]; // +0x0C
};

struct PlaySoundAtSecondActorWhenControlledActorCommand {
    Command header;            // +0x00
    uint32_t resourceTag; // +0x08
    uint32_t resourceCache; // +0x0C
    uint32_t soundFlags; // +0x10
    float farDistance; // +0x14
    float nearDistance; // +0x18
    uint8_t stored1C[4]; // +0x1C
};

struct FadeFrameOverlayColorCommand {
    Command header;            // +0x00
    uint8_t color[4]; // +0x08
};

struct ForkTimelineInsideRecurringGameClockWindowCommand {
    Command header;            // +0x00
    int32_t startTicks; // +0x08
    int32_t endTicks; // +0x0C
    int32_t periodTicks; // +0x10
    int32_t windowTicks; // +0x14
};

struct DriveFirstEnvironmentMapControlWithPackedArgumentCommand {
    Command header;            // +0x00
    uint32_t resourceTag; // +0x08
    uint32_t resourceCache; // +0x0C
    uint16_t taskArgument; // +0x10
    uint8_t stored12[2]; // +0x12
};

struct DriveSecondEnvironmentMapControlWithPackedArgumentCommand {
    Command header;            // +0x00
    uint32_t resourceTag; // +0x08
    uint32_t resourceCache; // +0x0C
    uint16_t taskArgument; // +0x10
    uint8_t stored12[2]; // +0x12
};

struct StartActorTimelineCommand {
    Command header;            // +0x00
    uint32_t resourceTag; // +0x08
    uint32_t resourceCache; // +0x0C
};

struct StartDefensiveMotionCommand {
    Command header;            // +0x00
    float speed; // +0x08
    int16_t loopCount; // +0x0C
    uint16_t parry; // +0x0E
    float blendIn; // +0x10
    float fadeOut; // +0x14
    uint8_t stored18[4]; // +0x18
};

struct StartDefensiveMotionOnPeerCommand {
    Command header;            // +0x00
    float speed; // +0x08
    int16_t loopCount; // +0x0C
    uint16_t parry; // +0x0E
    float blendIn; // +0x10
    float fadeOut; // +0x14
    uint8_t stored18[4]; // +0x18
};

struct ApplyActorBlowbackCommand {
    Command header;            // +0x00
    uint16_t explicitParameters; // +0x08
    int16_t reverse; // +0x0A
    float power; // +0x0C
    float damping; // +0x10
    float motionDuration; // +0x14
};

struct KillAllTasksBelongingToChildTimelineCommand {
    Command header;            // +0x00
    uint32_t resourceTag; // +0x08
    uint32_t resourceCache; // +0x0C
};

struct PlayDirectSoundAndRetainPlaybackHandleCommand {
    Command header;            // +0x00
    uint32_t resourceTag; // +0x08
    uint32_t resourceCache; // +0x0C
    uint8_t stored10[16]; // +0x10
};

struct TurnFirstActorTowardSecondInStepsCommand {
    Command header;            // +0x00
    float turnStep; // +0x08
};

struct EvaluateExpressionCommand {
    Command header;            // +0x00
    int16_t expressionType; // +0x08
    int16_t literalKind; // +0x0A
    // Optional four-byte literal follows at +0x0C for expressionType 28.
};

struct SetActorMovementScaleCommand {
    Command header;            // +0x00
    float movementScale; // +0x08
};

struct FadeGeneratedPointLightPowerRatioCommand {
    Command header;            // +0x00
    uint32_t resourceTag; // +0x08
    uint32_t resourceCache; // +0x0C
    float targetValue; // +0x10
};

struct FadeGeneratedPointLightRangeRatioCommand {
    Command header;            // +0x00
    uint32_t resourceTag; // +0x08
    uint32_t resourceCache; // +0x0C
    float targetValue; // +0x10
};

struct DispatchBattleMessageCommand {
    Command header;            // +0x00
    uint32_t messageMode; // +0x08
};

struct FadeScreenWashColorCommand {
    Command header;            // +0x00
    uint8_t color[4]; // +0x08
};

struct ExecuteChildTimelineCommand {
    Command header;            // +0x00
    uint32_t resourceTag; // +0x08
    uint32_t resourceCache; // +0x0C
    uint8_t stored10[4]; // +0x10
};

struct RefreshWeaponResourceOrSlotStateCommand {
    Command header;            // +0x00
    uint32_t updateMode; // +0x08
    int16_t weaponSlot; // +0x0C
    uint16_t requireStateOne; // +0x0E
};

struct StartSelectedWeaponKindTimelineCommand {
    Command header;            // +0x00
    uint32_t weaponKind; // +0x08
};

struct StartSelectedPeerWeaponKindTimelineCommand {
    Command header;            // +0x00
    uint32_t weaponKind; // +0x08
};

struct PlayFootstepSoundCommand {
    Command header;            // +0x00
    float farDistance; // +0x08
    float nearDistance; // +0x0C
    uint8_t stored10[4]; // +0x10
};

struct SetBattleMotionTagCommand {
    Command header;            // +0x00
    uint32_t motionIndex; // +0x08
};

struct BindActorWithPositionOffsetAndAttachmentPointCommand {
    Command header;            // +0x00
    uint8_t stored08[8]; // +0x08
    float attachmentOffset[4]; // +0x10
    int32_t attachmentPoint; // +0x20
    uint8_t stored24[12]; // +0x24
};

struct EnterZoneCommand {
    Command header;            // +0x00
    int32_t zoneId; // +0x08
    uint8_t stored0C[12]; // +0x0C
};

struct SetWeatherCommand {
    Command header;            // +0x00
    uint32_t weatherId; // +0x08
};

struct SetGameClockCommand {
    Command header;            // +0x00
    int32_t tickCount; // +0x08
};

struct SetDefaultWeatherResourceCommand {
    Command header;            // +0x00
    uint32_t resourceTag; // +0x08
    uint8_t stored0C[4]; // +0x0C
};

struct FadeMultiTextureAlphaCommand {
    Command header;            // +0x00
    uint32_t alpha; // +0x08
};

struct StartNamedCameraTransitionCommand {
    Command header;            // +0x00
    uint32_t resourceTag; // +0x08
    uint32_t resourceCache; // +0x0C
};

struct FadeFocusParametersCommand {
    Command header;            // +0x00
    float farDistance; // +0x08
    int32_t farNumber; // +0x0C
    float nearDistance; // +0x10
    uint32_t nearNumber; // +0x14
};

struct StartWeaponInOutTimelineCommand {
    Command header;            // +0x00
    int16_t inOut; // +0x08
    int16_t weaponSelector; // +0x0A
};

struct ReplaceRunningActorTimelineCommand {
    Command header;            // +0x00
    uint32_t resourceTag; // +0x08
    uint32_t resourceCache; // +0x0C
};

struct InvokeActorMagicActionByIndexCommand {
    Command header;            // +0x00
    uint32_t actionIndex; // +0x08
};

struct PlaySoundIntoIndexedHandleSlotCommand {
    Command header;            // +0x00
    uint32_t resourceTag; // +0x08
    uint32_t resourceCache; // +0x0C
    uint8_t stored10[16]; // +0x10
    int32_t soundSlot; // +0x20
};

struct StopSoundFromIndexedHandleSlotCommand {
    Command header;            // +0x00
    uint32_t resourceTag; // +0x08
    uint32_t resourceCache; // +0x0C
    uint8_t stored10[16]; // +0x10
    int32_t soundSlot; // +0x20
};

struct SetIdleMotionTagCommand {
    Command header;            // +0x00
    uint32_t motionIndex; // +0x08
};

struct SetRaceCommand {
    Command header;            // +0x00
    uint32_t value; // +0x08
};

struct SetFaceAndRaceAppearanceCommand {
    Command header;            // +0x00
    uint32_t value; // +0x08
};

struct SetHeadEquipmentCommand {
    Command header;            // +0x00
    uint32_t value; // +0x08
};

struct SetBodyEquipmentCommand {
    Command header;            // +0x00
    uint32_t value; // +0x08
};

struct SetHandEquipmentCommand {
    Command header;            // +0x00
    uint32_t value; // +0x08
};

struct SetLegEquipmentCommand {
    Command header;            // +0x00
    uint32_t value; // +0x08
};

struct SetFootEquipmentCommand {
    Command header;            // +0x00
    uint32_t value; // +0x08
};

struct SetMainWeaponEquipmentCommand {
    Command header;            // +0x00
    uint32_t value; // +0x08
};

struct SetSubWeaponEquipmentCommand {
    Command header;            // +0x00
    uint32_t value; // +0x08
};

struct SetRangedEquipmentCommand {
    Command header;            // +0x00
    uint32_t value; // +0x08
};

struct SendSchedulerValueToActorCommand {
    Command header;            // +0x00
    uint32_t value; // +0x08
};

struct SetAppearanceSelectorCommand {
    Command header;            // +0x00
    uint32_t value; // +0x08
};

struct SetModelScaleCommand {
    Command header;            // +0x00
    float modelScale; // +0x08
};

struct SuppressGeneratorStartsCommand {
    Command header;            // +0x00
    uint32_t value; // +0x08
};

struct OverrideConstraintForDurationCommand {
    Command header;            // +0x00
    int32_t constraintIndex; // +0x08
};

struct CreateFirstDollAtFixedYCommand {
    Command header;            // +0x00
    float height; // +0x08
};

struct CreateSecondDollAtFixedYCommand {
    Command header;            // +0x00
    float height; // +0x08
};

struct SetScreenAnchorSkeletonElementCommand {
    Command header;            // +0x00
    uint8_t elementIndex; // +0x08
    uint8_t stored09[3]; // +0x09
};

struct SetNamePositionSkeletonElementCommand {
    Command header;            // +0x00
    uint8_t elementIndex; // +0x08
    uint8_t stored09[3]; // +0x09
};

struct FadeFirstActorColorAndApplyFinalColorCommand {
    Command header;            // +0x00
    uint32_t targetColor; // +0x08
};

struct FadeSecondActorColorAndApplyFinalColorCommand {
    Command header;            // +0x00
    uint32_t targetColor; // +0x08
    uint8_t stored0C[4]; // +0x0C
};

struct UpdateWeaponResourceOrSlotStateCommand {
    Command header;            // +0x00
    uint32_t updateMode; // +0x08
    int16_t weaponSlot; // +0x0C
    uint16_t requireStateOne; // +0x0E
};

struct SetRunMotionTagCommand {
    Command header;            // +0x00
    uint32_t motionIndex; // +0x08
};

struct SetWalkMotionTagCommand {
    Command header;            // +0x00
    uint32_t motionIndex; // +0x08
};

struct ScheduleSoundVolumeChangeCommand {
    Command header;            // +0x00
    float targetVolume; // +0x08
    int32_t volumeDuration; // +0x0C
};

struct EnableConstraintOverrideCommand {
    Command header;            // +0x00
    int32_t constraintIndex; // +0x08
};

struct DisableConstraintOverrideCommand {
    Command header;            // +0x00
    int32_t constraintIndex; // +0x08
};

struct DriveFirstActorRotationCommand {
    Command header;            // +0x00
    float angles[3]; // +0x08
    uint8_t mode; // +0x14
    uint8_t stored15[3]; // +0x15
};

struct DriveSecondActorRotationCommand {
    Command header;            // +0x00
    float angles[3]; // +0x08
    uint8_t mode; // +0x14
};

struct RestoreDefaultMotionsOnActorBuildCommand {
    Command header;            // +0x00
    uint8_t enabled; // +0x08
    uint8_t stored09[3]; // +0x09
};

struct SetDeathMotionTypeCommand {
    Command header;            // +0x00
    uint32_t value; // +0x08
};

struct SetLookAtHeightSkeletonElementCommand {
    Command header;            // +0x00
    uint8_t elementIndex; // +0x08
    uint8_t stored09[3]; // +0x09
};

struct SelectWeatherKeyTableAndTransitionCommand {
    Command header;            // +0x00
    uint32_t tableIndex; // +0x08
    float transitionDuration; // +0x0C
};

struct ChooseRandomBranchGatedBySelectedExpansionBitCommand {
    Command header;            // +0x00
    uint32_t expansionBit; // +0x08
};

struct CancelTasksOwnedByCameraCommand {
    Command header;            // +0x00
    uint32_t resourceTag; // +0x08
    uint32_t resourceCache; // +0x0C
    uint8_t stored10[8]; // +0x10
};

struct PlaySoundWhenConfigurationFlag1IsSetCommand {
    Command header;            // +0x00
    uint32_t resourceTag; // +0x08
    uint32_t resourceCache; // +0x0C
    uint32_t soundFlags; // +0x10
    float farDistance; // +0x14
    float nearDistance; // +0x18
    uint8_t stored1C[4]; // +0x1C
};

struct ApplyTimedVerticalAnchorOffsetCommand {
    Command header;            // +0x00
    float verticalOffset; // +0x08
};

struct EnableWeaponSlotRefreshCommand {
    Command header;            // +0x00
    uint32_t enabled; // +0x08
};

struct SetRaceOverrideCommand {
    Command header;            // +0x00
    uint32_t value; // +0x08
};

struct EnableDirectMotionAttemptCommand {
    Command header;            // +0x00
    uint32_t value; // +0x08
};

struct EnableCameraRequestCommand {
    Command header;            // +0x00
    uint32_t enabled; // +0x08
};

struct SuppressDefaultMotionCommand {
    Command header;            // +0x00
    uint32_t enabled; // +0x08
};

struct RestrictInspectionCommand {
    Command header;            // +0x00
    uint32_t value; // +0x08
};

struct SetCameraLookAtSkeletonElementCommand {
    Command header;            // +0x00
    uint8_t elementIndex; // +0x08
    uint8_t stored09[3]; // +0x09
};

struct EnableSchedulerMotionResourceOverrideCommand {
    Command header;            // +0x00
    uint32_t enabled; // +0x08
};

struct ApplyDelayedMotionEffectCommand {
    Command header;            // +0x00
    uint16_t explicitParameters; // +0x08
    int16_t reverse; // +0x0A
    float power; // +0x0C
    float damping; // +0x10
    float motionDuration; // +0x14
};

struct SetZoneTimeOverrideCommand {
    Command header;            // +0x00
    int32_t tickCount; // +0x08
};

struct EnableBackgroundLightingCommand {
    Command header;            // +0x00
    uint32_t value; // +0x08
};

struct EnableDollChainMotionLookupCommand {
    Command header;            // +0x00
    uint32_t value; // +0x08
};

struct SetOrbitTiltAndBindFirstActorBySameBytesAsNameCommand {
    Command header;            // +0x00
    int16_t orbitTilt; // +0x08
    char nameTail[]; // +0x0A
};
#pragma pack(pop)
```

Command structs describe their named fields; the encoded size includes any stored tail.
`EvaluateExpressionCommand` has an optional literal described under opcode 0x6B.
For a variable-length actor name, read through the encoded command end.

All three offsets count bytes from the CHUNK start, including the shared 16-byte header.
For a payload slice, subtract 16 before indexing.
Each stream ends independently at opcode zero; do not derive stream length from adjacent offsets.
For each nonterminal record, advance by `4 * ((control >> 8) & 31)` bytes.
Initialization and end streams have four-byte tag prefixes; the main stream has eight-byte command prefixes.
Preserve every byte outside these walks, including alignment and stored gaps.

## Fields

The numbers cover 304,571 chunks in 29,431 physical DAT files.
Their payloads contain 50,793,200 bytes.

### AttachmentHeader

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `placement` | `uint32_t` | Serialized attachment word copied into the resource during load. Its further purpose in timeline playback is unestablished; preserve the stored value. | `0` (304,571); no placement override. |
| 0x04 | `storedValue` | `uint32_t` | Serialized attachment word copied into the resource during load. Its further purpose in timeline playback is unestablished; preserve the stored value. | `0` (304,571). |
| 0x08 | `firstReference` | `uint32_t` | First actor reference; cleared during load, then supplied by the task caller. | `0` = no stored actor reference (304,571). |
| 0x0C | `secondReference` | `uint32_t` | Second actor reference; cleared during load, then supplied by the task caller. | `0` = no stored actor reference (304,571). |

### TimelineHeader

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `attachment` | `AttachmentHeader` | Actor-placement descriptor. | 16 bytes; all fields zero in the files. |
| 0x10 | `initOffset` | `uint32_t` | Initialization-tag stream, relative to chunk start. | `48` (3,063), `64` (301,508); bytes. |
| 0x14 | `commandOffset` | `uint32_t` | Main timed-command stream, relative to chunk start. | `56` (1), `60` (3,062), `80` (301,508); bytes. |
| 0x18 | `endOffset` | `uint32_t` | End/restart-tag stream, relative to chunk start. | 96 to 4336 bytes; 105 distinct values; step 4. |
| 0x1C | `storedExtent` | `int32_t` | Replaced after loading by maximum elapsed wait plus duration. | 0 to 65535 timeline frames; 1,571 distinct values; step 1. |

The extent calculation includes the terminal main record.
It compares elapsed frames plus signed duration before adding that record’s signed wait.
Timeline frames use the client’s 60-frame-per-second clock; task rate scales waits and timed-command durations.
Game-clock fields use 60 ticks per game second, 3600 per game minute, and 216000 per game hour.

### ListTag and Command

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `control` | `uint32_t` | Low byte is opcode; bits 8..12 give record size in four-byte words. | Opcode and length are packed numbers; extra bit flags are the sum of the masks below. Main and tag-stream values follow. |
| 0x04 | `wait` | `int16_t` | Signed wait added before running this command. | Per-command values below, in timeline frames; negative values advance execution. |
| 0x06 | `duration` | `int16_t` | Signed duration passed to timed commands. | Per-command values below, in timeline frames. |

| Control bit | Mask | Meaning | Main records set | Initialization records set | End records set |
|---|---|---|---|---|---|
| 21 | `0x00200000` | Going by the original PS2 source, bit 21 belongs to YmCodeTag::padding (bits 19..30). Runtime opcode/stride readers mask it out. | 3,369 | 3,383 | 3,392 |
| 31 | `0x80000000` | Going by the original PS2 source, bit 31 is YmCodeTag::error_yet, an authoring/error marker. Runtime opcode/stride readers mask it out. | 0 | 14 | 9 |
| 13..20, 22..30 | `0x7FDFE000` | Going by the original PS2 source, bits 13..18 are YmCodeTag::work; bits 19..30 are YmCodeTag::padding. This grouped mask spans both fields. Current opcode/stride readers mask these out. | 0 | 0 | 0 |

For example, control `0x00200100` contains opcode `0x00`, length `1 * 4 = 4` bytes, and flag mask `0x00200000`.

### Initialization and end streams

End tag 1 restarts the timeline when the main stream ends.
The task’s own loop flag can also restart it.
A timeline starts without actors if it has end tag 1 or main command 0x52, unless main command 0xA2 occurs.

| Stream | Opcode | Meaning | Records | Record length in bytes |
|---|---|---|---|---|
| init | `0x00` | End list | 304,571 | `4`; bytes. |
| init | `0x37` | Initialization tags are only retained and searched by header; no scheduler initialization handler executes this opcode. Original authoring purpose remains unresolved. | 1 | `4`; bytes. |
| init | `0x69` | Initialization tags are only retained and searched by header; no scheduler initialization handler executes this opcode. Original authoring purpose remains unresolved. | 3,104 | `4`; bytes. |
| init | `0x6A` | Initialization tags are only retained and searched by header; no scheduler initialization handler executes this opcode. Original authoring purpose remains unresolved. | 3,104 | `4`; bytes. |
| end | `0x00` | End list | 304,571 | `4`; bytes. |
| end | `0x01` | Restart timeline | 562 | `4`; bytes. |
| end | `0x37` | Restart scanner recognizes only end tag 1. This tag is skipped by encoded stride and performs no end action. Original authoring purpose remains unresolved. | 1 | `4`; bytes. |
| end | `0x69` | Restart scanner recognizes only end tag 1. This tag is skipped by encoded stride and performs no end action. Original authoring purpose remains unresolved. | 3,104 | `4`; bytes. |
| end | `0x6A` | Restart scanner recognizes only end tag 1. This tag is skipped by encoded stride and performs no end action. Original authoring purpose remains unresolved. | 3,104 | `4`; bytes. |

Every initialization and end record in the files is exactly four bytes; these records have no argument bytes.
The client accepts every other nonzero byte opcode as No effect in these streams (0 records in the files). Initialization opcode 0x01 also has No effect (0 records); only the end stream uses it to restart.

### Main command list

Each row counts actual records reached by encoded strides.
Opcode zero ends the list; opcodes without a handler have no effect.
The client accepts all byte opcodes; values 0xC4..0xFF have no effect and occur zero times.

| Opcode | Meaning | Records | Length in bytes | Wait in frames | Duration in frames |
|---|---|---|---|---|---|
| `0x00` | End command list | 304,571 | `8`. | `0`, `29`. | `0`, `29`. |
| `0x01` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 304,571 | `8`. | 0 to 5804; 232 distinct values; step 1. | `0`, `1`, `2`, `10`, `16`, `20`, `24`, `30`, `36`, `46`, `49`, `50`, `60`, `68`, `76`, `80`, `82`, `100`, `103`, `108`, `109`, `112`, `116`, `120`, `125`, `130`, `140`, `160`, `180`, `188`, `192`, `198`, `200`, `208`, `220`, `222`, `228`, `230`, `232`, `244`, `250`, `256`, `280`, `288`, `296`, `341`, `348`, `388`, `392`, `440`, `480`, `600`, `989`, `1800`. |
| `0x02` | Start effect generator | 208,999 | `16`. | -1819 to 28785; 643 distinct values; step 1. | -224 to 14980; 632 distinct values; step 1. |
| `0x03` | Start child timeline | 147,295 | `16`. | -1020 to 16536; 429 distinct values; step 1. | 0 to 1050; 101 distinct values; step 1. |
| `0x04` | Start camera transition | 81,521 | `24`. | 0 to 20089; 1,323 distinct values; step 1. | 0 to 20089; 1,268 distinct values; step 1. |
| `0x05` | Play motion on first actor | 71,521 | `40`. | 0 to 17990; 594 distinct values; step 1. | 0 to 1732; 607 distinct values; step 1. |
| `0x06` | Play motion on second actor | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0x07` | Retain first attachment for duration | 941 | `12`. | `0`, `1`, `2`, `30`, `35`, `45`, `56`, `120`, `300`. | 0 to 18000; 68 distinct values; step 1. |
| `0x08` | Retain second attachment for duration | 19 | `12`. | `0`, `1`, `2`, `3`, `260`. | `4`, `48`, `80`, `82`, `100`, `111`, `140`, `180`, `190`, `222`, `234`, `240`, `270`, `300`, `316`, `320`, `340`. |
| `0x09` | Start master-actor timeline with actors exchanged | 4,418 | `16`. | 0 to 1770; 65 distinct values; step 1. | `0`, `900`. |
| `0x0A` | Play sound at first actor | 102,132 | `32`. | 0 to 2550; 333 distinct values; step 1. | `0`, `3`, `6`, `12`, `26`, `28`, `30`, `34`, `36`, `38`, `39`, `40`, `41`, `42`, `44`, `45`, `46`, `48`, `50`, `51`, `52`, `53`, `54`, `55`, `56`, `57`, `58`, `60`, `62`, `64`, `65`, `70`, `72`, `76`, `80`, `83`, `84`, `106`, `112`, `120`, `128`, `130`, `132`, `133`, `146`, `158`, `166`, `202`, `205`, `236`, `248`, `256`, `260`, `276`, `292`, `324`, `356`, `360`, `376`, `380`, `388`, `390`, `420`, `800`. |
| `0x0B` | Play sound at second actor | 20,257 | `32`. | 0 to 465; 145 distinct values; step 1. | `0`, `17`, `26`, `43`, `60`, `70`, `80`, `90`, `102`, `139`. |
| `0x0C` | Slide door | 12,267 | `24`. | 0 to 585; 65 distinct values; step 1. | `0`, `1`, `2`, `5`, `6`, `7`, `8`, `9`, `10`, `12`, `13`, `14`, `15`, `16`, `17`, `20`, `21`, `22`, `25`, `26`, `27`, `30`, `34`, `35`, `39`, `40`, `45`, `50`, `51`, `55`, `56`, `59`, `60`, `61`, `68`, `70`, `73`, `76`, `80`, `82`, `85`, `90`, `100`, `105`, `120`, `127`, `130`, `140`, `150`, `160`, `166`, `180`, `184`, `210`, `230`, `240`, `326`, `330`, `360`, `464`, `495`. |
| `0x0D` | Rotate door | 5,582 | `24`. | `-5400`, `0`, `1`, `2`, `5`, `6`, `9`, `10`, `15`, `20`, `21`, `23`, `30`, `35`, `40`, `50`, `60`, `63`, `65`, `70`, `75`, `80`, `81`, `85`, `90`, `100`, `120`, `140`, `200`, `300`, `330`, `395`, `450`, `465`, `480`. | `0`, `2`, `5`, `10`, `15`, `20`, `30`, `40`, `50`, `60`, `65`, `70`, `75`, `80`, `85`, `90`, `100`, `120`, `140`, `200`, `300`, `360`, `395`, `460`, `465`. |
| `0x0E` | Fade screen trail | 8,553 | `20`. | 0 to 7808; 209 distinct values; step 1. | 0 to 660; 132 distinct values; step 1. |
| `0x0F` | Fade scene texture tint | 457 | `12`. | 0 to 11744; 71 distinct values; step 1. | `0`, `1`, `2`, `3`, `4`, `5`, `7`, `8`, `10`, `12`, `15`, `20`, `25`, `30`, `40`, `50`, `60`, `65`, `70`, `75`, `80`, `85`, `90`, `100`, `110`, `115`, `120`, `130`, `135`, `140`, `150`, `160`, `170`, `180`, `200`, `210`, `220`, `230`, `240`, `249`, `290`, `300`, `320`, `360`, `400`, `500`, `660`, `670`, `700`, `958`. |
| `0x10` | Start timed progress task | 12,978 | `8`. | 0 to 1200; 152 distinct values; step 1. | 0 to 700; 125 distinct values; step 1. |
| `0x11` | First actor approaches second | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0x12` | First actor jumps backward | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0x13` | Second actor approaches first | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0x14` | Second actor jumps backward | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0x15` | Create first attachment doll | 3,503 | `8`. | `0`, `1`, `2`, `3`, `4`, `5`, `6`, `7`, `9`, `10`, `11`, `12`, `14`, `22`, `25`, `29`, `30`, `32`, `35`, `42`, `60`, `62`, `67`, `105`, `114`, `131`, `143`, `150`, `282`. | `0`, `4`. |
| `0x16` | Create second attachment doll | 1,130 | `8`. | `0`, `1`, `2`, `3`, `4`, `5`, `6`, `7`, `8`, `9`, `12`, `14`, `20`, `21`, `22`, `30`, `31`, `34`, `38`, `40`, `51`, `61`, `63`, `68`, `69`, `71`, `73`, `74`, `75`, `79`, `81`, `96`, `101`, `103`, `119`, `142`, `144`, `152`, `206`, `350`. | `0`. |
| `0x17` | Remove first attachment doll | 136 | `8`. | `0`, `1`, `2`, `3`, `4`, `5`, `6`, `9`, `10`, `13`, `14`, `16`, `19`, `20`, `24`, `30`, `32`, `33`, `34`, `38`, `40`, `51`, `54`, `56`, `58`, `60`, `63`, `64`, `68`, `70`, `72`, `75`, `76`, `96`, `103`, `137`, `138`, `139`. | `0`. |
| `0x18` | Remove second attachment doll | 165 | `8`. | `0`, `1`, `2`, `3`, `4`, `5`, `7`, `8`, `9`, `10`, `12`, `14`, `22`, `25`, `30`, `34`, `37`, `40`, `43`, `47`, `48`, `53`, `54`, `55`, `56`, `57`, `59`, `80`, `88`, `120`, `128`, `140`. | `0`. |
| `0x19` | Invoke actor magic action | 327 | `12`. | `0`, `180`. | `0`. |
| `0x1A` | Find or create named actor and place it | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0x1B` | Bind first actor by name | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0x1C` | Bind second actor by name | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0x1D` | Move lift to scheduled floor | 66 | `24`. | `0`, `2`, `3`, `10`, `200`, `400`, `480`, `720`. | `0`, `2`, `3`, `10`, `200`, `400`, `480`, `720`. |
| `0x1E` | Stop generator | 32,567 | `16`. | -419 to 7140; 251 distinct values; step 1. | `0`, `20`, `40`, `242`, `300`, `600`, `900`. |
| `0x1F` | Run timed first-actor action | 4,119 | `12`. | `0`, `1`, `2`, `4`, `5`, `6`, `10`, `12`, `14`, `15`, `16`, `18`, `20`, `22`, `24`, `26`, `27`, `28`, `30`, `32`, `36`, `38`, `40`, `42`, `44`, `46`, `48`, `50`, `58`, `69`, `80`, `85`, `100`, `110`, `119`, `120`, `132`, `136`, `180`, `183`, `199`, `242`, `247`, `284`, `312`, `320`, `374`, `376`. | 10 to 10000; 230 distinct values; step 1. |
| `0x20` | Run timed second-actor action | 16,723 | `12`. | 0 to 400; 103 distinct values; step 1. | 0 to 435; 275 distinct values; step 1. |
| `0x21` | Play damage motion selected by battle damage tier | 3,776 | `36`. | `0`, `2`, `8`, `15`, `20`, `25`, `65`. | `0`. |
| `0x22` | Create first attachment doll with registration | 849 | `12`. | `0`, `1`, `2`, `3`, `4`, `5`, `6`, `7`, `8`, `9`, `10`, `11`, `13`, `16`, `18`, `20`, `25`, `30`, `36`, `37`, `38`, `40`, `46`, `50`, `59`, `62`, `66`, `72`, `100`, `111`, `123`, `140`, `149`, `161`. | `0`, `43`. |
| `0x23` | Create second attachment doll with registration | 2,667 | `12`. | `0`, `1`, `2`, `3`, `4`, `5`, `8`, `9`, `10`, `15`, `20`, `24`, `30`, `32`, `34`, `50`, `68`, `96`, `108`, `110`, `115`. | `0`, `40`, `45`, `50`, `60`, `90`, `114`, `116`, `120`, `140`, `160`. |
| `0x24` | Start selected actor event-handler timeline | 1,782 | `8`. | `1`, `4`. | `0`. |
| `0x25` | Play battle-selected damage motion on peer | 7,368 | `36`. | 0 to 4129; 110 distinct values; step 1. | `0`, `2`, `3`, `4`, `5`, `6`, `7`, `8`, `9`, `10`, `11`, `12`, `13`, `14`, `15`, `16`, `17`, `18`, `19`, `20`, `21`, `22`, `23`, `24`, `25`, `26`, `27`, `28`, `29`, `30`, `31`, `32`, `33`, `34`, `35`, `36`, `37`, `38`, `39`, `40`, `41`, `42`, `43`, `44`, `45`, `46`, `47`, `48`, `49`, `50`, `54`, `56`, `60`, `75`, `80`. |
| `0x26` | Drive first actor along path | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0x27` | Drive second actor along path | 101 | `40`. | `0`, `1`, `10`, `30`, `50`, `60`, `200`, `400`, `599`, `600`, `840`, `850`, `1040`, `1150`, `1198`, `1200`, `1440`, `1798`, `1800`, `1940`, `2400`, `2700`, `3000`, `3600`. | `30`, `400`, `600`, `900`, `1000`, `1100`, `1198`, `1200`, `1300`, `1400`, `1500`, `1600`, `1800`, `2000`, `2040`, `2400`, `2500`, `2600`, `2700`, `3000`, `3600`. |
| `0x28` | Select and play system motion | 7,023 | `12`. | 0 to 7718; 158 distinct values; step 1. | `0`, `70`. |
| `0x29` | Fade first actor color | 8,854 | `16`. | 0 to 530; 148 distinct values; step 1. | 0 to 380; 92 distinct values; step 1. |
| `0x2A` | Fade second actor color | 1,858 | `16`. | 0 to 190; 113 distinct values; step 1. | 0 to 150; 66 distinct values; step 1. |
| `0x2B` | Process next battle message | 7 | `12`. | `0`. | `0`. |
| `0x2C` | Start afterimage trail | 2,330 | `88`. | `0`, `2`, `3`, `4`, `5`, `6`, `7`, `8`, `9`, `10`, `11`, `12`, `13`, `14`, `15`, `16`, `17`, `18`, `19`, `20`, `21`, `22`, `25`, `26`, `28`, `30`, `32`, `33`, `34`, `35`, `40`, `42`, `43`, `44`, `48`, `49`, `54`, `58`, `60`, `62`, `80`, `86`, `88`, `92`, `94`, `98`, `104`, `110`, `114`, `118`, `120`, `124`, `130`, `135`, `140`, `142`, `146`, `170`. | 10 to 248; 69 distinct values; step 1. |
| `0x2D` | Retire generator clones | 9,297 | `16`. | 0 to 4100; 115 distinct values; step 1. | `0`, `12`. |
| `0x2E` | Register first attachment for duration | 6,960 | `8`. | `0`, `1`, `5`, `10`, `20`, `24`, `28`, `30`, `60`, `120`. | 1 to 842; 288 distinct values; step 1. |
| `0x2F` | Lock first actor direction for duration | 12,294 | `8`. | `0`, `1`, `3`, `14`, `20`, `22`, `24`, `28`, `30`, `32`, `34`, `35`, `36`, `38`, `39`, `40`, `42`, `44`, `46`, `48`, `50`, `58`, `60`, `200`, `300`. | 1 to 10000; 292 distinct values; step 1. |
| `0x30` | Start child timeline for each battle target | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0x31` | Battle-target block marker; no direct effect | 2,795 | `8`. | `0`, `1`, `2`, `3`, `4`, `5`, `6`, `7`, `8`, `9`. | `0`, `28`, `30`, `40`. |
| `0x32` | Advance battle target and jump to next target block | 4,639 | `8`. | 0 to 314; 244 distinct values; step 1. | `0`, `30`. |
| `0x33` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0x34` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0x35` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 1 | `8`. | `0`. | `0`. |
| `0x36` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0x37` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 3 | `8`. | `0`, `5`. | `0`. |
| `0x38` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 2 | `8`. | `5`. | `0`. |
| `0x39` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 3 | `12`, `16`. | `0`. | `0`. |
| `0x3A` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0x3B` | Start retained child timeline | 12,909 | `16`. | `0`, `1`, `76`, `600`, `752`. | `0`. |
| `0x3C` | Start actor-resource child timeline | 1,112 | `16`. | `0`, `1`, `2`, `3`, `4`, `5`, `6`, `8`, `9`, `10`, `11`, `12`, `15`, `16`, `17`, `18`, `19`, `20`, `22`, `24`, `25`, `26`, `29`, `30`, `34`, `40`, `82`, `110`. | `0`, `108`. |
| `0x3D` | Choose random branch when expansion bit zero is available | 8,017 | `8`. | `0`, `1`. | `0`. |
| `0x3E` | End random-branch selection block; no direct effect | 8,020 | `8`. | `0`, `1`, `7`, `11`, `12`, `18`, `26`, `30`, `39`, `50`, `70`, `74`, `80`, `155`, `939`. | `0`. |
| `0x3F` | Stop generator with end generator | 3,887 | `28`. | -4792 to 660; 118 distinct values; step 1. | `-820`, `0`, `15`, `18`, `60`, `61`, `120`, `148`, `250`, `440`. |
| `0x40` | Drive first environment-map control | 205 | `16`. | `0`, `1`, `2`, `16`, `52`, `87`, `120`. | `34`, `35`, `40`, `42`, `50`, `56`, `60`, `64`, `66`, `71`, `74`, `80`, `84`, `90`, `91`, `95`, `98`, `99`, `100`, `110`, `120`, `130`, `132`, `138`, `140`, `147`, `150`, `170`, `190`, `200`, `220`, `260`, `270`, `300`, `350`, `460`, `480`, `575`, `600`. |
| `0x41` | Drive second environment-map control | 145 | `16`. | `0`, `1`, `2`, `3`, `4`, `5`, `9`, `12`, `64`, `66`. | `5`, `6`, `8`, `18`, `20`, `22`, `38`, `51`, `60`, `64`, `70`, `72`, `77`, `80`, `83`, `84`, `90`, `97`, `100`, `110`, `113`, `115`, `117`, `120`, `131`, `140`, `141`, `148`, `150`, `160`, `180`, `210`, `220`, `230`, `234`, `240`, `740`. |
| `0x42` | Fade texture U offset | 185 | `16`. | `0`, `1`, `2`, `3`, `4`, `5`, `6`, `7`, `9`, `10`, `13`, `16`, `19`, `22`, `27`, `33`, `38`, `41`, `48`, `60`, `70`, `100`, `120`. | `0`, `1`, `2`, `3`, `4`, `5`, `6`, `13`, `30`, `34`, `42`, `44`, `46`, `50`, `59`, `62`, `65`, `71`, `74`, `78`, `82`, `84`, `90`, `91`, `97`, `110`, `117`, `120`, `132`, `134`, `136`, `140`, `146`, `147`, `150`, `160`, `180`, `190`, `194`, `196`, `200`, `220`, `258`, `266`, `296`, `310`, `340`, `350`, `470`, `600`. |
| `0x43` | Fade texture U offset on peer | 557 | `16`. | `0`, `1`, `2`, `3`, `4`, `5`, `6`, `7`, `8`, `11`, `12`, `13`, `14`, `19`, `20`, `22`, `23`, `24`, `25`, `28`, `30`, `31`, `35`, `38`, `40`, `41`, `42`, `44`, `47`, `50`, `57`, `60`, `62`, `67`, `74`, `75`, `77`, `79`, `80`, `82`, `92`, `94`, `97`, `100`, `110`, `112`, `126`, `135`, `136`, `137`, `140`. | 0 to 915; 72 distinct values; step 1. |
| `0x44` | Fade texture V offset | 43 | `16`. | `0`, `1`, `2`, `3`, `4`, `7`, `9`, `14`, `20`, `35`. | `0`, `1`, `2`, `5`, `6`, `19`, `25`, `26`, `71`, `87`, `90`, `98`, `104`, `118`, `120`, `135`, `150`, `156`, `170`, `180`, `192`. |
| `0x45` | Fade texture V offset on peer | 292 | `16`. | `0`, `1`, `2`, `3`, `4`, `5`, `7`, `8`, `9`, `10`, `11`, `13`, `15`, `16`, `17`, `19`, `20`, `22`, `23`, `26`, `28`, `30`, `34`, `40`, `41`, `50`, `58`, `66`, `69`, `78`, `83`, `90`, `100`, `132`. | `0`, `1`, `2`, `3`, `4`, `5`, `6`, `52`, `60`, `64`, `70`, `77`, `80`, `83`, `87`, `89`, `90`, `96`, `98`, `100`, `104`, `110`, `111`, `112`, `115`, `117`, `120`, `135`, `138`, `140`, `142`, `150`, `156`, `160`, `170`, `180`, `192`, `198`, `240`. |
| `0x46` | Fade generated element color | 977 | `16`. | 0 to 362; 101 distinct values; step 1. | `0`, `1`, `2`, `3`, `4`, `5`, `6`, `7`, `8`, `9`, `10`, `11`, `12`, `14`, `15`, `16`, `18`, `19`, `20`, `23`, `24`, `25`, `26`, `27`, `28`, `30`, `31`, `32`, `34`, `35`, `36`, `37`, `38`, `39`, `40`, `44`, `45`, `46`, `48`, `50`, `55`, `60`, `65`, `70`, `75`, `80`, `86`, `96`, `100`, `110`, `118`, `120`, `150`, `160`, `170`, `200`, `220`, `250`, `362`. |
| `0x47` | Fade generated element color on peer | 576 | `16`. | 0 to 2398; 77 distinct values; step 1. | `0`, `1`, `2`, `3`, `4`, `5`, `6`, `7`, `8`, `10`, `11`, `12`, `14`, `16`, `18`, `19`, `20`, `21`, `22`, `23`, `24`, `25`, `26`, `27`, `29`, `30`, `31`, `32`, `34`, `35`, `36`, `40`, `43`, `44`, `45`, `47`, `48`, `49`, `50`, `52`, `54`, `60`, `63`, `65`, `69`, `70`, `78`, `80`, `90`, `100`, `105`. |
| `0x48` | Ramp generated element value | 49 | `16`. | `0`, `1`, `4`, `8`, `9`, `10`, `15`, `28`, `37`, `40`, `42`, `60`, `67`, `124`, `230`. | `0`, `12`, `14`, `20`, `25`, `28`, `30`, `40`, `47`, `49`, `50`, `52`, `59`, `60`, `67`, `80`, `154`, `180`, `310`, `330`, `528`, `600`, `915`. |
| `0x49` | Ramp generated element value on peer | 8 | `16`. | `0`, `16`, `19`, `26`, `76`. | `0`, `4`, `15`, `16`, `40`, `72`. |
| `0x4A` | Play sound at second actor when controlled actor | 4 | `32`. | `1`. | `0`. |
| `0x4B` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0x4C` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0x4D` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0x4E` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0x4F` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0x50` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 11,757 | `8`. | `0`, `1`. | `0`. |
| `0x51` | Fade frame-overlay color | 22 | `12`. | `0`, `10`, `30`, `50`, `60`, `70`, `100`, `120`, `150`, `188`, `300`, `7808`. | `30`, `50`, `60`, `70`, `100`, `120`, `150`, `180`, `200`, `300`. |
| `0x52` | Fork timeline inside recurring game-clock window | 517 | `24`. | `0`, `5`, `10`, `20`, `30`, `50`, `80`, `300`, `325`, `7430`. | `0`. |
| `0x53` | Find nearest battle target | 2,475 | `32`. | 0 to 324; 189 distinct values; step 1. | `0`, `80`. |
| `0x54` | Drive first environment-map control with packed argument | 101 | `20`. | `0`, `1`, `2`, `3`, `5`, `15`, `21`, `30`, `34`, `59`, `60`, `100`, `120`, `180`, `360`, `365`. | `60`, `62`, `80`, `90`, `92`, `97`, `100`, `110`, `116`, `120`, `124`, `125`, `127`, `130`, `131`, `140`, `145`, `150`, `170`, `174`, `180`, `198`, `199`, `200`, `204`, `210`, `220`, `230`, `250`, `300`, `320`, `330`, `350`, `360`, `365`, `528`, `915`. |
| `0x55` | Drive second environment-map control with packed argument | 74 | `20`. | `0`, `1`, `4`, `5`, `9`, `21`, `32`, `60`, `68`, `73`, `77`. | `20`, `54`, `60`, `90`, `93`, `100`, `107`, `108`, `110`, `117`, `120`, `129`, `130`, `134`, `135`, `145`, `150`, `160`, `180`, `200`, `580`, `2400`. |
| `0x56` | Run timed actions for battle targets | 4,003 | `12`. | 0 to 390; 141 distinct values; step 1. | 10 to 521; 272 distinct values; step 1. |
| `0x57` | Start actor timeline | 25,497 | `16`. | 0 to 1799; 149 distinct values; step 1. | `0`, `38`, `40`, `46`, `60`, `62`, `64`, `72`, `80`, `116`, `390`. |
| `0x58` | Restore target camera | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0x59` | Lock first actor status for duration | 17,848 | `8`. | `0`, `1`, `2`, `3`, `4`, `6`, `8`, `10`, `12`, `14`, `16`, `17`, `18`, `20`, `22`, `24`, `25`, `26`, `27`, `28`, `29`, `30`, `32`, `33`, `34`, `35`, `36`, `37`, `38`, `40`, `42`, `44`, `45`, `46`, `48`, `50`, `52`, `54`, `57`, `60`, `61`, `65`, `80`, `90`, `92`, `93`, `109`, `110`, `120`, `133`, `140`, `152`, `169`, `181`, `210`, `232`, `240`. | 1 to 10000; 320 distinct values; step 1. |
| `0x5A` | Start defensive motion | 340 | `28`. | `0`, `2`, `38`. | `0`. |
| `0x5B` | Start defensive motion on peer | 2 | `28`. | `0`, `18`. | `30`. |
| `0x5C` | Start movement timeline | 1,107 | `12`. | `0`. | `0`. |
| `0x5D` | Start selected movement handler timeline | 78 | `8`. | `1`, `4`. | `0`. |
| `0x5E` | Apply actor blowback | 410 | `24`. | `0`, `1`, `2`, `3`, `4`, `5`, `6`, `7`, `9`, `10`, `11`, `12`, `13`, `14`, `15`, `16`, `18`, `19`, `20`, `21`, `22`, `23`, `24`, `25`, `26`, `27`, `30`, `31`, `32`, `33`, `34`, `35`, `37`, `38`, `39`, `42`, `44`, `45`, `46`, `52`, `54`, `56`, `60`, `62`, `64`, `66`, `69`, `73`, `74`, `108`, `114`, `153`, `192`. | `0`, `9`, `15`. |
| `0x5F` | Kill all tasks belonging to child timeline | 6,211 | `16`. | `0`, `1`, `2`, `3`, `4`, `5`, `6`, `7`, `8`, `9`, `10`, `14`, `15`, `16`, `17`, `18`, `20`, `21`, `22`, `25`, `28`, `30`, `31`, `32`, `35`, `36`, `37`, `38`, `40`, `41`, `45`, `46`, `47`, `50`, `58`, `60`, `65`, `70`, `75`, `77`, `78`, `80`, `87`, `90`, `94`, `100`, `107`, `120`, `123`, `130`, `159`, `160`, `180`, `187`, `190`, `200`, `208`, `300`, `389`, `530`, `560`, `601`. | `0`, `20`, `28`, `148`, `160`. |
| `0x60` | Play direct sound and retain playback handle | 6,989 | `32`. | 0 to 840; 257 distinct values; step 1. | `0`, `30`, `42`, `60`, `90`, `165`, `180`, `761`. |
| `0x61` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0x62` | Turn first actor toward second in steps | 214 | `12`. | `10`, `275`, `300`. | `35`, `300`. |
| `0x63` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0x64` | Conditional fork | 11,557 | `8`. | `0`. | `0`. |
| `0x65` | Conditional fork | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0x66` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0x67` | Finish conditional branch task | 11,398 | `8`. | `0`. | `0`. |
| `0x68` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0x69` | Begin nested conditional block; no direct effect | 26,058 | `8`. | `0`, `1`. | `0`. |
| `0x6A` | Finish conditional block task | 26,058 | `8`. | `0`. | `0`. |
| `0x6B` | Evaluate expression | 34,669 | `12`, `16`. | `0`. | `0`. |
| `0x6C` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0x6D` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0x6E` | Set actor movement scale | 86 | `12`. | `48`, `90`. | `72`, `120`. |
| `0x6F` | Fade generated point-light power ratio | 753 | `20`. | `0`, `1`, `10`, `20`, `30`, `32`, `35`, `40`, `41`, `50`, `51`, `52`, `55`, `57`, `60`, `61`, `63`, `66`, `70`, `71`, `80`, `89`, `99`, `100`, `111`, `120`, `130`, `150`, `156`, `164`, `193`, `200`, `230`, `260`, `281`, `292`, `301`, `305`, `400`. | `0`, `1`, `10`, `20`, `30`, `32`, `33`, `34`, `35`, `37`, `38`, `39`, `40`, `45`, `49`, `50`, `51`, `52`, `54`, `55`, `56`, `59`, `60`, `61`, `62`, `63`, `66`, `68`, `71`, `73`, `74`, `76`, `81`, `90`, `100`, `120`, `124`, `130`, `150`, `160`, `200`, `220`, `221`, `234`, `240`, `248`, `250`, `252`, `253`, `259`, `262`, `264`, `266`, `267`, `275`, `281`, `292`, `300`, `305`, `400`. |
| `0x70` | Fade generated point-light range ratio | 438 | `20`. | `0`, `1`, `2`, `30`, `40`, `47`, `50`, `70`, `200`. | `0`, `1`, `5`, `6`, `10`, `20`, `30`, `40`, `50`. |
| `0x71` | Dispatch battle message | 83 | `12`. | `0`, `80`, `85`, `90`, `91`, `95`, `107`. | `0`. |
| `0x72` | Fade screen-wash color | 776 | `12`. | 0 to 7733; 85 distinct values; step 1. | `0`, `1`, `2`, `3`, `4`, `5`, `6`, `8`, `9`, `10`, `12`, `14`, `15`, `16`, `18`, `19`, `20`, `24`, `27`, `28`, `29`, `30`, `33`, `35`, `39`, `40`, `45`, `47`, `50`, `54`, `60`, `70`, `75`, `80`, `83`, `90`, `100`, `120`, `130`, `155`, `180`, `200`, `230`, `250`, `260`, `300`, `383`, `600`. |
| `0x73` | Execute child timeline | 2,259 | `20`. | 0 to 1240; 83 distinct values; step 1. | `0`, `105`. |
| `0x74` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 6 | `20`. | `0`, `288`, `365`. | `300`, `380`, `700`, `730`. |
| `0x75` | Refresh weapon resource or slot state | 3,268 | `16`. | `0`, `1`, `3`, `4`, `5`, `6`, `7`, `8`, `10`, `11`, `13`, `15`, `18`, `22`, `25`, `26`, `30`, `38`, `39`, `40`, `43`, `44`, `46`, `50`, `51`, `52`, `57`, `60`, `67`, `76`, `82`, `85`, `86`, `90`, `96`, `104`, `112`, `115`, `120`, `128`, `151`, `155`, `245`, `294`, `352`, `1197`. | `0`, `1`, `10`, `15`, `20`, `38`, `56`, `58`, `60`, `86`, `100`, `103`, `110`, `112`, `120`, `124`, `125`, `128`, `156`, `174`, `182`, `195`, `215`, `290`, `420`, `615`. |
| `0x76` | Start selected weapon-kind timeline | 88 | `12`. | `0`. | `0`. |
| `0x77` | Start selected peer weapon-kind timeline | 111 | `12`. | `0`, `1`. | `0`. |
| `0x78` | Play footstep sound | 1,694 | `20`. | 5 to 366; 116 distinct values; step 1. | `0`, `2`, `120`, `360`. |
| `0x79` | Set battle motion tag | 670 | `12`. | `0`, `1`, `2`, `6`, `10`, `56`, `60`, `62`, `64`, `85`, `99`, `120`, `9856`, `9912`. | `0`. |
| `0x7A` | Bind actor with position offset and attachment point | 228 | `48`. | `0`, `1`, `2`, `4`, `5`, `6`, `14`, `20`. | `25`, `50`, `74`, `98`, `104`, `141`, `156`, `168`, `169`, `212`, `220`, `222`, `271`. |
| `0x7B` | Enter zone | 25 | `24`. | `0`, `1`. | `0`. |
| `0x7C` | Set weather | 80 | `12`. | `0`, `1`, `35`, `585`, `1000`, `1200`, `5804`. | `0`, `20`, `40`, `192`, `200`, `430`. |
| `0x7D` | Set game clock | 175 | `12`. | `0`, `1`, `5`, `20`, `450`, `500`, `550`, `700`, `750`, `900`, `970`, `2300`. | `0`, `10`, `20`, `40`, `50`, `600`, `900`, `1900`. |
| `0x7E` | Set default weather resource | 2 | `16`. | `0`. | `0`. |
| `0x7F` | Fade multi-texture alpha | 15 | `12`. | `0`, `5`, `18`, `30`, `32`, `109`. | `1`, `5`, `60`, `171`. |
| `0x80` | Clone battle status and run procedure magic | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0x81` | Start camera transition | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0x82` | Fade focus parameters | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0x83` | Restore focus parameters from area | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0x84` | Start weapon in/out timeline | 136 | `12`. | `26`, `28`, `30`, `31`, `32`, `34`, `36`, `40`. | `0`. |
| `0x85` | Replace running actor timeline | 2,592 | `16`. | `0`, `1`, `2`, `5`, `10`, `45`. | `0`. |
| `0x86` | Request actor color reset | 11 | `8`. | `0`, `16`, `19`. | `0`. |
| `0x87` | Invoke actor magic action | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0x88` | Lock actor color for duration | 497 | `12`. | `0`, `1`, `10`, `12`, `45`, `60`, `274`. | `0`, `10`, `52`, `71`, `87`, `92`, `94`, `100`, `110`, `112`, `120`, `124`, `130`, `138`, `140`, `142`, `150`, `152`, `154`, `170`, `172`, `177`, `180`, `190`, `220`, `222`, `250`, `260`, `270`, `275`, `300`, `350`, `657`. |
| `0x89` | Lock actor look-at for duration | 504 | `12`. | `0`, `25`, `92`. | `74`, `84`, `86`, `98`, `120`, `148`, `160`, `164`, `178`, `192`, `274`, `800`, `836`. |
| `0x8A` | Play sound into indexed handle slot | 62 | `36`. | `0`, `5`, `10`, `12`, `15`, `19`, `30`, `35`, `37`, `50`, `55`, `56`, `59`, `60`, `69`, `70`, `72`, `80`, `82`, `90`, `120`, `180`, `200`. | `0`. |
| `0x8B` | Stop sound from indexed handle slot | 51 | `36`. | `0`, `1`, `2`, `8`, `10`, `11`, `15`, `21`, `50`, `70`, `80`, `91`, `100`, `107`, `110`, `181`, `411`. | `0`. |
| `0x8C` | Set idle motion tag | 684 | `12`. | `0`, `1`, `2`, `29`, `184`, `300`. | `0`. |
| `0x8D` | Set race | 252 | `12`. | `0`. | `0`. |
| `0x8E` | Set face and race appearance | 252 | `12`. | `0`. | `0`. |
| `0x8F` | Set head equipment | 252 | `12`. | `0`. | `0`. |
| `0x90` | Set body equipment | 252 | `12`. | `0`. | `0`. |
| `0x91` | Set hand equipment | 252 | `12`. | `0`. | `0`. |
| `0x92` | Set leg equipment | 252 | `12`. | `0`. | `0`. |
| `0x93` | Set foot equipment | 252 | `12`. | `0`. | `0`. |
| `0x94` | Set main weapon equipment | 252 | `12`. | `0`. | `0`. |
| `0x95` | Set sub weapon equipment | 236 | `12`. | `0`, `1`. | `0`. |
| `0x96` | Set ranged equipment | 84 | `12`. | `0`. | `0`. |
| `0x97` | Send scheduler value to actor | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0x98` | Set appearance selector | 197 | `12`. | `0`, `1`, `9`. | `0`. |
| `0x99` | Set model scale | 7 | `12`. | `0`. | `0`. |
| `0x9A` | Suppress generator starts | 428 | `12`. | `0`, `1`, `2`, `3`, `5`, `8`, `50`. | `0`. |
| `0x9B` | Override constraint for duration | 48 | `12`. | `191`, `208`, `219`. | `110`, `137`, `155`, `171`. |
| `0x9C` | Create first doll at fixed Y | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0x9D` | Create second doll at fixed Y | 1 | `12`. | `1`. | `0`. |
| `0x9E` | Set screen-anchor skeleton element | 45 | `12`. | `0`, `1`. | `0`. |
| `0x9F` | Set name-position skeleton element | 32 | `12`. | `0`. | `0`. |
| `0xA0` | Fade first actor color and apply final color | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0xA1` | Fade second actor color and apply final color | 1 | `16`. | `8`. | `8`. |
| `0xA2` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. Presence of this opcode also blocks automatic actorless start through CanStartWithoutActors. | 32 | `8`. | `0`, `1`. | `0`. |
| `0xA3` | Update weapon resource or slot state | 1,691 | `16`. | `0`, `1`, `2`, `3`, `4`, `5`, `6`, `8`, `10`, `11`, `12`, `16`, `17`, `20`, `22`, `25`, `27`, `28`, `30`, `32`, `34`, `35`, `38`, `40`, `42`, `45`, `50`, `52`, `55`, `63`, `64`, `66`, `68`, `70`, `71`, `74`, `75`, `85`, `92`, `93`, `95`, `102`, `115`, `123`, `136`, `139`, `146`, `176`, `184`, `189`, `207`, `241`, `300`. | `0`, `84`, `90`, `96`, `156`. |
| `0xA4` | Set run motion tag | 468 | `12`. | `0`, `1`, `2`, `4`, `7`, `10`, `15`, `17`, `18`, `62`, `67`, `86`. | `0`. |
| `0xA5` | Set walk motion tag | 470 | `12`. | `0`, `1`, `4`, `5`, `10`, `16`, `17`, `22`, `25`, `30`. | `0`. |
| `0xA6` | Schedule sound-volume change | 2 | `16`. | `0`. | `0`. |
| `0xA7` | Enable constraint override | 14 | `12`. | `0`, `1`, `5`, `26`, `63`. | `0`. |
| `0xA8` | Disable constraint override | 11 | `12`. | `0`, `1`. | `0`. |
| `0xA9` | Drive first actor rotation | 5 | `24`. | `60`. | `960`. |
| `0xAA` | Drive second actor rotation | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0xAB` | Restore default motions on actor build | 4 | `12`. | `1`. | `0`. |
| `0xAC` | Set death-motion type | 10 | `12`. | `0`, `10`. | `0`. |
| `0xAD` | Set look-at-height skeleton element | 14 | `12`. | `0`, `1`. | `0`. |
| `0xAE` | Select weather key table and transition | 28 | `16`. | `2`. | `0`. |
| `0xAF` | Choose random branch gated by selected expansion bit | 3 | `12`. | `0`. | `0`. |
| `0xB0` | Cancel tasks owned by camera | 525 | `24`. | `0`, `1`, `10`, `20`, `30`, `35`, `40`, `50`, `60`, `68`, `80`, `90`, `100`, `110`, `120`, `122`, `130`, `134`, `138`, `140`, `150`, `160`, `170`, `179`, `180`, `182`, `190`, `192`, `200`, `210`, `240`, `250`, `257`, `260`, `270`, `280`, `300`, `340`, `360`, `366`, `390`, `400`, `410`, `420`, `450`, `480`, `540`, `600`, `720`, `900`. | `0`, `50`. |
| `0xB1` | Reset first actor color during motion | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0xB2` | Reset second actor color during motion | 9 | `8`. | `0`, `1`. | `0`. |
| `0xB3` | Play sound when configuration flag 1 is set | 200 | `32`. | `100`. | `0`. |
| `0xB4` | Apply timed vertical anchor offset | 8 | `12`. | `0`. | `600`. |
| `0xB5` | Attach timed actor link | 107 | `8`. | `0`, `1`, `2`, `42`, `150`, `1200`. | `2`, `58`, `80`, `88`, `100`, `104`, `108`, `116`, `122`, `168`, `172`, `180`, `188`, `198`, `200`, `212`, `226`, `247`, `298`, `324`, `380`, `1200`. |
| `0xB6` | Enable weapon-slot refresh | 8 | `12`. | `0`. | `0`, `300`. |
| `0xB7` | Set race override | 76 | `12`. | `0`. | `0`. |
| `0xB8` | Enable direct-motion attempt | 42 | `12`. | `0`. | `0`. |
| `0xB9` | Enable camera request | 150 | `12`. | 0 to 800; 65 distinct values; step 1. | `0`. |
| `0xBA` | Suppress default motion | 664 | `12`. | 0 to 960; 160 distinct values; step 1. | `0`, `368`. |
| `0xBB` | Restrict inspection | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0xBC` | Enable footsteps for duration | 8 | `8`. | `0`. | `228`, `360`, `406`, `436`. |
| `0xBD` | Set camera-look-at skeleton element | 2 | `12`. | `0`. | `0`. |
| `0xBE` | Enable scheduler motion resource override | 188 | `12`. | `0`. | `0`. |
| `0xBF` | Apply delayed motion effect | 49 | `24`. | `0`, `1`, `2`, `3`, `4`, `5`, `10`, `12`, `20`, `26`, `30`, `35`, `42`, `50`, `52`, `60`. | `2`, `3`, `4`, `5`, `6`, `10`, `20`, `29`, `40`, `46`, `56`, `62`, `64`, `65`, `80`, `86`, `95`, `96`. |
| `0xC0` | Set zone time override | 3 | `12`. | `0`. | `0`. |
| `0xC1` | Enable background lighting | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0xC2` | Enable doll-chain motion lookup | 1 | `12`. | `0`. | `0`. |
| `0xC3` | Set orbit tilt and bind first actor by same bytes as name | 2 | `12`. | `0`. | `0`. |
| `0xC4` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0xC5` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0xC6` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0xC7` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0xC8` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0xC9` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0xCA` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0xCB` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0xCC` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0xCD` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0xCE` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0xCF` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0xD0` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0xD1` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0xD2` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0xD3` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0xD4` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0xD5` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0xD6` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0xD7` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0xD8` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0xD9` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0xDA` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0xDB` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0xDC` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0xDD` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0xDE` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0xDF` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0xE0` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0xE1` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0xE2` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0xE3` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0xE4` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0xE5` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0xE6` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0xE7` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0xE8` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0xE9` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0xEA` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0xEB` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0xEC` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0xED` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0xEE` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0xEF` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0xF0` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0xF1` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0xF2` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0xF3` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0xF4` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0xF5` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0xF6` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0xF7` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0xF8` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0xF9` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0xFA` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0xFB` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0xFC` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0xFD` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0xFE` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 0 | No records in the files. | No records in the files. | No records in the files. |
| `0xFF` | No command action: dispatcher returns 0 through its default arm. Signed wait still affects timeline timing; encoded size selects the next record. | 0 | No records in the files. | No records in the files. | No records in the files. |

### Command fields

Offsets below start at each command’s control word, not at the chunk payload.
Wait and duration always use the common header above.
Resource names are four raw bytes, compared as little-endian words; spaces and `?` are significant.
A resource cache word is zero in file form and becomes a handle after lookup.
A BGRA word stores blue, green, red, alpha from lowest to highest byte.
Actor tint uses 128 for the normal level; 0 alpha is transparent.
An animation frame is one step of motion; 60 timeline frames = 1 second.
Stored fields account for gaps between named arguments and bytes through the encoded record end.
For a command with no named arguments, all bytes after the common header are stored bytes.

#### 0x02: Start effect generator

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `resourceTag` | `uint32_t` | Four raw bytes naming a [effect generator](Chunk_05.md). | 13168 to 2054646887 as a four-byte identifier; 15,767 distinct values; step 1. |
| 0x0C | `resourceCache` | `uint32_t` | Resolved resource handle after loading | `0`; runtime. |

Resource-name examples in the files: `g000` (`808464487`), `gp00` (`808480871`).

**`special resourceTag` values**

| Value | Meaning | Records |
|---|---|---|
| `coll` | Skip an uncached generator start when scheduler spawn state is 1. | 2 |
| `sd03` | Skip an uncached generator start when scheduler spawn state is 1. | 11 |
| `sd01` | Skip an uncached generator start when scheduler spawn state is 1. | 111 |

#### 0x03: Start child timeline

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `resourceTag` | `uint32_t` | Four raw bytes naming a [child timeline](Chunk_07.md). | 544432483 to 2975951211 as a four-byte identifier; 3,036 distinct values; step 1. |
| 0x0C | `resourceCache` | `uint32_t` | Resolved resource handle after loading | `0`; runtime. |

Resource-name examples in the files: `cast` (`1953718627`), `shot` (`1953458291`).

#### 0x04: Start camera transition

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `resourceTag` | `uint32_t` | Four raw bytes naming a [camera transition](Chunk_06.md). | 538992994 to 2054847098 as a four-byte identifier; 17,351 distinct values; step 1. |
| 0x0C | `resourceCache` | `uint32_t` | Resolved resource handle after loading | `0`; runtime. |
| 0x10 | `stored10` | `uint8_t[]` | Retained bytes at +0x10..+0x17. Loader copies them, but no timeline reader consumes them. Closed opcode and callee chains pass only named arguments or bounded subrecords to later tasks; skipped bytes never reach runtime fields or external APIs. | `8`; bytes per record. Byte values: `0`, `1`, `2`, `16`, `17`, `33`, `41`, `64`, `110`, `128`, `190`, `204`. |

Resource-name examples in the files: `c001` (`825241699`), `c002` (`842018915`).

#### 0x05: Play motion on first actor

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `resourceTag` | `uint32_t` | Four raw bytes naming a [motion](Chunk_2B.md). The high byte also selects the motion layer. | 540044650 to 1918989671 as a four-byte identifier; 5,432 distinct values; step 1. |
| 0x0C | `resourceCache` | `uint32_t` | Resolved resource handle after loading | `0`; runtime. |
| 0x10 | `weight` | `float` | Contribution of this motion to the pose; 1 = full weight. | 4 distinct stored values, rounded: `0.320001`, `1`, `12`; multiplier. |
| 0x14 | `speed` | `float` | Going by the original PS2 source, IdleKickMotionTag::speed is the float playback-speed field at +0x14; this handler computes motion speed from resource length and duration. Preserve its serialized value; no all-binary nonread claim is made. | `1`, `1.02344`; multiplier. |
| 0x18 | `blendIn` | `uint16_t` | Frames to blend into this motion; 0 uses 1 frame. | `0`, `1`, `2`, `3`, `4`, `5`, `6`, `7`, `8`, `9`, `10`, `11`, `12`, `13`, `14`, `15`, `16`, `17`, `18`, `20`, `22`, `23`, `24`, `25`, `26`, `27`, `28`, `29`, `30`, `34`, `35`, `36`, `40`, `43`, `45`, `50`, `51`, `60`, `80`, `90`, `100`, `120`, `150`; frames. |
| 0x1A | `layerExit` | `uint16_t` | Going by the original PS2 source, IdleKickMotionTag::layer_exit_frame is the unsigned 16-bit layer-exit frame count at +0x1A. Preserve its serialized value; no all-binary nonread claim is made. | `0`; frames. |
| 0x1C | `motionParameters` | `uint32_t` | Going by the original PS2 source, +0x1C packs return_idle_frame bits 0..15, nloop bits 16..22, is_sync bit 23, layer_no bits 24..27, and playpart_no bits 28..31. Current motion call uses return frames and loops; opcode 5 also uses playpart_no as its motion-half selector. | 0 to 536936478 packed; 242 distinct values; step 1. |
| 0x20 | `soundSlot` | `int32_t` | Going by the original PS2 source, IdleKickMotionTag::key_frame_id is the signed key-frame identifier at +0x20; this motion handler does not forward it. Preserve its serialized value; no all-binary nonread claim is made. | `0` (71,519), `10` (2); index. |
| 0x24 | `stored24` | `uint8_t[]` | Going by the original PS2 source, IdleKickMotionTag::key_frame_res is the four-byte runtime key-frame resource pointer/cache at +0x24. Preserve its serialized value; no all-binary nonread claim is made. | `4`; bytes per record. Byte values: `0`, `2`, `3`, `8`, `9`, `16`, `17`, `44`, `112`, `229`. |

| Packed part | Bits | Values in the files |
|---|---|---|
| Return to idle (0 = no timed fade) | 0..15 | `0`, `1`, `2`, `4`, `5`, `6`, `7`, `8`, `10`, `12`, `13`, `14`, `15`, `16`, `18`, `19`, `20`, `21`, `22`, `23`, `24`, `25`, `26`, `27`, `28`, `29`, `30`, `31`, `32`, `34`, `36`, `37`, `38`, `40`, `42`, `45`, `50`, `57`, `60`, `64`, `75`, `98`, `140`; frames at 60 fps. |
| Loop count (0 = repeat indefinitely; 1 = play once) | 16..22 | `0`, `1`, `2`, `3`, `4`, `5`, `6`, `7`, `8`, `9`, `10`, `11`, `12`, `13`, `14`, `15`, `16`, `17`, `18`, `19`, `20`, `21`, `22`, `23`, `24`, `25`, `27`, `28`, `29`, `30`, `33`, `34`, `36`, `38`, `40`, `45`, `50`, `51`, `60`, `63`, `76`, `84`, `100`, `106`; repeats. |
| Motion half | 28..31 | `0`, `1`, `2`; selector. |

Bit 23 has no effect and is set in 38 records. Bits 24..27 are never set, not used by the client.
A return-to-idle length of 0 gives no timed fade; a loop count of 0 repeats indefinitely.

For system motion, half selector 1 plays the first half; 2 plays the second half; other values play the full motion.
For opcode 0x05, resource-tag high byte `?` selects system motion; ASCII `0`..`6` select layers 0..6.
Other high bytes select layer 0. The packed layer and sync bits do not select those behaviors.

**`motion half` values**

| Value | Meaning | Records |
|---|---|---|
| `0` | Full motion. | 70,666 |
| `1` | First half of system motion. | 431 |
| `2` | Second half of system motion. | 424 |
| `3` | Full motion. | 0 |
| `4` | Full motion. | 0 |
| `5` | Full motion. | 0 |
| `6` | Full motion. | 0 |
| `7` | Full motion. | 0 |
| `8` | Full motion. | 0 |
| `9` | Full motion. | 0 |
| `10` | Full motion. | 0 |
| `11` | Full motion. | 0 |
| `12` | Full motion. | 0 |
| `13` | Full motion. | 0 |
| `14` | Full motion. | 0 |
| `15` | Full motion. | 0 |

The half selector affects system motion (`?`) only; numbered motion layers use the whole resource.

**`resourceTag high byte` values**

| Value | Meaning | Records |
|---|---|---|
| `0x30 (0)` | Play on motion layer 0. | 5,293 |
| `0x31 (1)` | Play on motion layer 1. | 176 |
| `0x32 (2)` | Play on motion layer 2. | 46 |
| `0x33 (3)` | Play on motion layer 3. | 4 |
| `0x34 (4)` | Play on motion layer 4. | 1 |
| `0x35 (5)` | Play on motion layer 5. | 94 |
| `0x36 (6)` | Play on motion layer 6. | 1 |
| `0x3F (?)` | Play the actor's system motion; match the first three name bytes. | 65,882 |
| `Other byte values` | Play on motion layer 0. | 24 |

Resource-name examples in the files: `gud?` (`1063548263`), `at0?` (`1060140129`).

**`special resourceTag` values**

| Value | Meaning | Records |
|---|---|---|
| `ded?` | Use the actor's ordinary system-motion resource unless opcode 0xBE enables resource override. | 1,682 |
| `cor?` | Use the actor's ordinary system-motion resource unless opcode 0xBE enables resource override. | 2,459 |

#### 0x06: Play motion on second actor

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `resourceTag` | `uint32_t` | Four raw bytes naming a [motion](Chunk_2B.md). | No records in the files. |
| 0x0C | `resourceCache` | `uint32_t` | Resolved resource handle after loading | No records in the files. |
| 0x10 | `weight` | `float` | Contribution of this motion to the pose; 1 = full weight. | No records in the files. |
| 0x14 | `speed` | `float` | Going by the original PS2 source, IdleKickMotionTag::speed is the float playback-speed field at +0x14; this handler computes motion speed from resource length and duration. Preserve its serialized value; no all-binary nonread claim is made. | No records in the files. |
| 0x18 | `blendIn` | `uint16_t` | Frames to blend into this motion; 0 uses 1 frame. | No records in the files. |
| 0x1A | `layerExit` | `uint16_t` | Going by the original PS2 source, IdleKickMotionTag::layer_exit_frame is the unsigned 16-bit layer-exit frame count at +0x1A. Preserve its serialized value; no all-binary nonread claim is made. | No records in the files. |
| 0x1C | `motionParameters` | `uint32_t` | Going by the original PS2 source, +0x1C packs return_idle_frame bits 0..15, nloop bits 16..22, is_sync bit 23, layer_no bits 24..27, and playpart_no bits 28..31. Current motion call uses return frames and loops; opcode 6 does not use the top nine bits. | No records in the files. |
| 0x20 | `soundSlot` | `int32_t` | Going by the original PS2 source, IdleKickMotionTag::key_frame_id is the signed key-frame identifier at +0x20; this motion handler does not forward it. Preserve its serialized value; no all-binary nonread claim is made. | No records in the files. |
| variable | `storedBytes` | `uint8_t[]` | Retained bytes at +0x24 through encoded record end. Loader copies them, but no timeline reader consumes them. Closed opcode and callee chains pass only named arguments or bounded subrecords to later tasks; skipped bytes never reach runtime fields or external APIs. No corpus records exist for this opcode; this states decoder behavior for an overlong record, not an observed tail length. | No records in the files. |

The client accepts loop counts 0..127 in bits 16..22: 0 repeats indefinitely, 1 plays once. Return-to-idle length is bits 0..15 in frames. Bits 23..31 have no effect for this opcode; no records occur in the files.

#### 0x07: Retain first attachment for duration

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `stored08` | `uint8_t[]` | Retained bytes at +0x08..+0x0B. Loader copies them, but no timeline reader consumes them. Closed opcode and callee chains pass only named arguments or bounded subrecords to later tasks; skipped bytes never reach runtime fields or external APIs. | `4`; bytes per record. Byte values: `0`. |

#### 0x08: Retain second attachment for duration

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `stored08` | `uint8_t[]` | Retained bytes at +0x08..+0x0B. Loader copies them, but no timeline reader consumes them. Closed opcode and callee chains pass only named arguments or bounded subrecords to later tasks; skipped bytes never reach runtime fields or external APIs. | `4`; bytes per record. Byte values: `0`. |

#### 0x09: Start master-actor timeline with actors exchanged

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `resourceTag` | `uint32_t` | Four raw bytes naming a [child timeline](Chunk_07.md). | 36 distinct values in the files. |
| 0x0C | `resourceCache` | `uint32_t` | Resolved resource handle after loading | `0`; runtime. |

**`resourceTag` values**

| Value | Meaning | Records |
|---|---|---|
| `808477299` | Child timeline named `sb00`. | 4 |
| `812411243` | Child timeline named `kil0`. | 4 |
| `812936803` | Child timeline named `cnt0`. | 32 |
| `812938099` | Child timeline named `sst0`. | 6 |
| `813067635` | Child timeline named `smv0`. | 6 |
| `825254515` | Child timeline named `sb01`. | 4 |
| `825259123` | Child timeline named `st01`. | 5 |
| `828470387` | Child timeline named `sta1`. | 2 |
| `829187428` | Child timeline named `del1`. | 5 |
| `829188459` | Child timeline named `kil1`. | 3 |
| `829584743` | Child timeline named `gur1`. | 45 |
| `829715315` | Child timeline named `sst1`. | 6 |
| `842031731` | Child timeline named `sb02`. | 4 |
| `842036339` | Child timeline named `st02`. | 6 |
| `845247603` | Child timeline named `sta2`. | 2 |
| `845964644` | Child timeline named `del2`. | 11 |
| `858808947` | Child timeline named `sb03`. | 4 |
| `875586163` | Child timeline named `sb04`. | 4 |
| `892363379` | Child timeline named `sb05`. | 4 |
| `909140595` | Child timeline named `sb06`. | 4 |
| `925917811` | Child timeline named `sb07`. | 4 |
| `942695027` | Child timeline named `sb08`. | 4 |
| `959472243` | Child timeline named `sb09`. | 4 |
| `1684960371` | Child timeline named `stnd`. | 4 |
| `1685222759` | Child timeline named `gurd`. | 46 |
| `1735221604` | Child timeline named `damg`. | 58 |
| `1751738467` | Child timeline named `chih`. | 1 |
| `1751998820` | Child timeline named `damh`. | 14 |
| `1768712555` | Child timeline named `kili`. | 2 |
| `1819044203` | Child timeline named `kill`. | 1 |
| `1835099244` | Child timeline named `ldam`. | 1 |
| `1835099245` | Child timeline named `mdam`. | 135 |
| `1953065059` | Child timeline named `chit`. | 1,992 |
| `1953065068` | Child timeline named `lhit`. | 1,899 |
| `2036430707` | Child timeline named `sway`. | 46 |
| `2037539184` | Child timeline named `pary`. | 46 |

#### 0x0A: Play sound at first actor

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `resourceTag` | `uint32_t` | Four raw bytes naming a [sound](Chunk_3D.md). | 808464688 to 2053204851 as a four-byte identifier; 1,934 distinct values; step 1. |
| 0x0C | `resourceCache` | `uint32_t` | Resolved resource handle after loading | `0`; runtime. |
| 0x10 | `soundFlags` | `uint32_t` | Sound distance controls; bit 8 uses ordinary vertical separation | Bit flags: each number is the sum of the masks of the bits that are on. See the bits below. |
| 0x14 | `farDistance` | `float` | Distance from the camera beyond which the sound is silent; 0 uses the current far default (initially 30 world units). | 0 to 5999.98 world units; 177 distinct values. |
| 0x18 | `nearDistance` | `float` | Camera distance at which the sound begins fading; 0 uses the current near default (initially 3 world units). | 22 distinct stored values, rounded: `0`, `3`, `6`, `10`, `13`, `14`, `20`, `21`, `30`, `50`, `60`, `100`, `700`; world units. |
| 0x1C | `stored1C` | `uint8_t[]` | Retained bytes at +0x1C..+0x1F. Loader copies them, but no timeline reader consumes them. Closed opcode and callee chains pass only named arguments or bounded subrecords to later tasks; skipped bytes never reach runtime fields or external APIs. | `4`; bytes per record. Byte values: `0`, `65`, `239`, `254`, `255`. |

| Total | Bits it contains | Records |
|---|---|---|
| `0` | None | 102,086 |
| `256` | `0x00000100` | 38 |
| `1114636284` | `0x00000004` + `0x00000008` + `0x00000010` + `0x00000020` + `0x00000040` + `0x00000080` + `0x00000100` + `0x00000200` + `0x00000400` + `0x00000800` + `0x00001000` + `0x00002000` + `0x00004000` + `0x00008000` + `0x00010000` + `0x00020000` + `0x00040000` + `0x00080000` + `0x00200000` + `0x00400000` + `0x02000000` + `0x40000000` | 1 |
| `1119092736` | `0x00040000` + `0x00100000` + `0x00200000` + `0x00800000` + `0x02000000` + `0x40000000` | 7 |

| Bit | Mask | Meaning | Records set |
|---|---|---|---|
| 2 | `0x00000004` | Discarded by this sound path: only mask 0x00000100 selects vertical-distance mode. This bit is not forwarded into audio task state. | 1 |
| 3 | `0x00000008` | Discarded by this sound path: only mask 0x00000100 selects vertical-distance mode. This bit is not forwarded into audio task state. | 1 |
| 4 | `0x00000010` | Discarded by this sound path: only mask 0x00000100 selects vertical-distance mode. This bit is not forwarded into audio task state. | 1 |
| 5 | `0x00000020` | Discarded by this sound path: only mask 0x00000100 selects vertical-distance mode. This bit is not forwarded into audio task state. | 1 |
| 6 | `0x00000040` | Discarded by this sound path: only mask 0x00000100 selects vertical-distance mode. This bit is not forwarded into audio task state. | 1 |
| 7 | `0x00000080` | Discarded by this sound path: only mask 0x00000100 selects vertical-distance mode. This bit is not forwarded into audio task state. | 1 |
| 8 | `0x00000100` | Use ordinary 3D distance; clear counts vertical separation three times. | 39 |
| 9 | `0x00000200` | Discarded by this sound path: only mask 0x00000100 selects vertical-distance mode. This bit is not forwarded into audio task state. | 1 |
| 10 | `0x00000400` | Discarded by this sound path: only mask 0x00000100 selects vertical-distance mode. This bit is not forwarded into audio task state. | 1 |
| 11 | `0x00000800` | Discarded by this sound path: only mask 0x00000100 selects vertical-distance mode. This bit is not forwarded into audio task state. | 1 |
| 12 | `0x00001000` | Discarded by this sound path: only mask 0x00000100 selects vertical-distance mode. This bit is not forwarded into audio task state. | 1 |
| 13 | `0x00002000` | Discarded by this sound path: only mask 0x00000100 selects vertical-distance mode. This bit is not forwarded into audio task state. | 1 |
| 14 | `0x00004000` | Discarded by this sound path: only mask 0x00000100 selects vertical-distance mode. This bit is not forwarded into audio task state. | 1 |
| 15 | `0x00008000` | Discarded by this sound path: only mask 0x00000100 selects vertical-distance mode. This bit is not forwarded into audio task state. | 1 |
| 16 | `0x00010000` | Discarded by this sound path: only mask 0x00000100 selects vertical-distance mode. This bit is not forwarded into audio task state. | 1 |
| 17 | `0x00020000` | Discarded by this sound path: only mask 0x00000100 selects vertical-distance mode. This bit is not forwarded into audio task state. | 1 |
| 18 | `0x00040000` | Discarded by this sound path: only mask 0x00000100 selects vertical-distance mode. This bit is not forwarded into audio task state. | 8 |
| 19 | `0x00080000` | Discarded by this sound path: only mask 0x00000100 selects vertical-distance mode. This bit is not forwarded into audio task state. | 1 |
| 20 | `0x00100000` | Discarded by this sound path: only mask 0x00000100 selects vertical-distance mode. This bit is not forwarded into audio task state. | 7 |
| 21 | `0x00200000` | Discarded by this sound path: only mask 0x00000100 selects vertical-distance mode. This bit is not forwarded into audio task state. | 8 |
| 22 | `0x00400000` | Discarded by this sound path: only mask 0x00000100 selects vertical-distance mode. This bit is not forwarded into audio task state. | 1 |
| 23 | `0x00800000` | Discarded by this sound path: only mask 0x00000100 selects vertical-distance mode. This bit is not forwarded into audio task state. | 7 |
| 25 | `0x02000000` | Discarded by this sound path: only mask 0x00000100 selects vertical-distance mode. This bit is not forwarded into audio task state. | 8 |
| 30 | `0x40000000` | Discarded by this sound path: only mask 0x00000100 selects vertical-distance mode. This bit is not forwarded into audio task state. | 8 |
| 0, 1, 24, 26, 27, 28, 29, 31 | `0xBD000003` | These input bits are discarded by the shared sound path. Only mask 0x00000100 reaches the vertical-distance selector; no other flag bit enters the sound element. | 0 |

For example, `256` = `0x00000100`.

Resource-name examples in the files: `skaz` (`2053204851`), `sotr` (`1920233331`).

Special sound names `shit` and `skaz` first try a name whose first byte is ASCII `1`, `2` or `3` for the actor's corresponding model-resource type; the original name is the fallback.

#### 0x0B: Play sound at second actor

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `resourceTag` | `uint32_t` | Four raw bytes naming a [sound](Chunk_3D.md). | 808464435 to 1953065075 as a four-byte identifier; 1,331 distinct values; step 1. |
| 0x0C | `resourceCache` | `uint32_t` | Resolved resource handle after loading | `0`; runtime. |
| 0x10 | `soundFlags` | `uint32_t` | Sound distance controls; bit 8 uses ordinary vertical separation | Bit flags: each number is the sum of the masks of the bits that are on. See the bits below. |
| 0x14 | `farDistance` | `float` | Distance from the camera beyond which the sound is silent; 0 uses the current far default (initially 30 world units). | 0 to 2000 world units; 77 distinct values. |
| 0x18 | `nearDistance` | `float` | Camera distance at which the sound begins fading; 0 uses the current near default (initially 3 world units). | 20 distinct stored values, rounded: `0`, `0.2`, `3`, `4`, `5`, `9.19999`, `9.99999`, `10`, `20.01`, `30`, `60`; world units. |
| 0x1C | `stored1C` | `uint8_t[]` | Retained bytes at +0x1C..+0x1F. Loader copies them, but no timeline reader consumes them. Closed opcode and callee chains pass only named arguments or bounded subrecords to later tasks; skipped bytes never reach runtime fields or external APIs. | `4`; bytes per record. Byte values: `0`. |

| Bit | Mask | Meaning | Records set |
|---|---|---|---|
| 8 | `0x00000100` | Use ordinary 3D distance; clear counts vertical separation three times. | 80 |
| 0, 1, 2, 3, 4, 5, 6, 7, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31 | `0xFFFFFEFF` | These input bits are discarded by the shared sound path. Only mask 0x00000100 reaches the vertical-distance selector; no other flag bit enters the sound element. | 0 |

| Total | Bits it contains | Records |
|---|---|---|
| `0` | None | 20,177 |
| `256` | `0x00000100` | 80 |

For example, `256` = `0x00000100`.

Resource-name examples in the files: `shit` (`1953065075`), `shil` (`1818847347`).

Special sound names `shit` and `skaz` first try a name whose first byte is ASCII `1`, `2` or `3` for the actor's corresponding model-resource type; the original name is the fallback.

#### 0x0C: Slide door

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `endpoint[0]` | `float` | Door translation target, X. | -160 to 12.428 world units; 78 distinct values. |
| 0x0C | `endpoint[1]` | `float` | Door translation target, Y. | -100 to 200 world units; 137 distinct values. |
| 0x10 | `endpoint[2]` | `float` | Door translation target, Z. | 14 distinct stored values, rounded: `-9`, `-3`, `-2`, `-1.5`, `0`, `1.19209e-07`, `0.001`, `0.01`, `1.5`, `1.7`, `2`, `3.5`, `9`; world units. |
| 0x14 | `arrayIndex` | `uint32_t` | Door part to translate; index in the door's four transform tracks. | The client uses tracks 0..3; each index selects the matching part in the door's transform array. |

**`arrayIndex` values**

| Value | Meaning | Records |
|---|---|---|
| `0` | Translate door track 0 (part 1). | 9,612 |
| `1` | Translate door track 1 (part 2). | 2,455 |
| `2` | Translate door track 2 (part 3). | 110 |
| `3` | Translate door track 3 (part 4). | 90 |

#### 0x0D: Rotate door

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `endpoint[0]` | `float` | Door rotation target, X. | 23 distinct stored values, rounded: `-6.283` (-360 degrees), `-1.74528` (-100 degrees), `-1.57075` (-90 degrees), `-1.04716` (-60 degrees), `-0.785375` (-45 degrees), `-0.541036` (-31 degrees), `-0.523583` (-30 degrees), `-0.453772` (-26 degrees), `-0.366508` (-21 degrees), `-7.45058e-09`, `0` (0 degrees), `3.72529e-09`, `1.03725e-07`, `0.174528` (10 degrees), `0.191981` (11 degrees), `0.261792` (15 degrees), `0.366508` (21 degrees), `0.523583` (30 degrees), `1.04717` (60 degrees), `1.57075` (90 degrees), `1.60566` (92 degrees), `6.283` (360 degrees); radians. |
| 0x0C | `endpoint[1]` | `float` | Door rotation target, Y. | 31 distinct stored values, rounded: `-2.09433` (-120 degrees), `-1.57075` (-90 degrees), `-1.48349` (-85 degrees), `-1.39623` (-80 degrees), `-1.39622` (-80 degrees), `-1.30896` (-75 degrees), `-1.23915` (-71 degrees), `-1.22169` (-70 degrees), `0` (0 degrees), `4.56353e-10`, `2.00089e-09`, `0.523583` (30 degrees), `1.22169` (70 degrees), `1.39622` (80 degrees), `1.39623` (80 degrees), `1.48349` (85 degrees), `1.57075` (90 degrees); radians. |
| 0x10 | `endpoint[2]` | `float` | Door rotation target, Z. | 37 distinct stored values, rounded: `-6.283` (-360 degrees), `-3.1415` (-180 degrees), `-2.70518` (-155 degrees), `-1.57075` (-90 degrees), `-1.39622` (-80 degrees), `-1.22169` (-70 degrees), `-0.558489` (-32 degrees), `-0.523591` (-30 degrees), `-0.523584` (-30 degrees), `-0.523583` (-30 degrees), `-0.488678` (-28 degrees), `-0.174528` (-10 degrees), `-0.0872639` (-5 degrees), `-0.0174528` (-1 degrees), `-7.45058e-09`, `0` (0 degrees), `0.0174528` (1 degrees), `0.0872639` (5 degrees), `0.174528` (10 degrees), `0.488678` (28 degrees), `0.523583` (30 degrees), `0.523584` (30 degrees), `0.558489` (32 degrees), `0.872639` (50 degrees), `1.22169` (70 degrees), `1.39622` (80 degrees), `1.57075` (90 degrees), `3.1415` (180 degrees), `6.283` (360 degrees); radians. |
| 0x14 | `arrayIndex` | `uint32_t` | Door part to rotate; index in the door's four transform tracks. | The client uses tracks 0..3; each index selects the matching part in the door's transform array. |

**`arrayIndex` values**

| Value | Meaning | Records |
|---|---|---|
| `0` | Rotate door track 0 (part 1). | 2,916 |
| `1` | Rotate door track 1 (part 2). | 2,202 |
| `2` | Rotate door track 2 (part 3). | 232 |
| `3` | Rotate door track 3 (part 4). | 232 |

Door angles use the client’s approximation of radians.
Common values include 0.0174528 = 1 degree, 0.523583 = 30 degrees, 1.57075 = 90 degrees, and 3.1415 = 180 degrees.
Negative values turn the opposite way.

#### 0x0E: Fade screen trail

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `targetColor` | `uint32_t` | Target packed BGRA color | 0 to 2021687424 color; 89 distinct values; step 1. |
| 0x0C | `targetScale` | `float` | Target crop/zoom factor for the previous-frame image; sample texture coordinates from 1 - scale to scale. Scale 1 uses the whole image, 0.9 uses 0.1..0.9. | 25 distinct stored values, rounded: `0`, `0.8`, `0.85`, `0.86`, `0.87`, `0.88`, `0.89`, `0.9`, `0.900001`, `0.91`, `0.92`, `0.93`, `0.94`, `0.95`, `0.96`, `0.97`, `0.98`, `0.99`, `0.995`, `0.999`, `1`; multiplier. |
| 0x10 | `stored10` | `uint8_t[]` | Retained bytes at +0x10..+0x13. Loader copies them, but no timeline reader consumes them. Closed opcode and callee chains pass only named arguments or bounded subrecords to later tasks; skipped bytes never reach runtime fields or external APIs. | `4`; bytes per record. Byte values: `0`. |

#### 0x0F: Fade scene texture tint

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `color[0]` | `uint8_t` | Target red level; 0 contributes none of this color. | `0`, `2`, `4`, `5`, `6`, `7`, `8`, `10`, `16`, `28`, `30`, `45`, `48`, `50`, `60`, `64`, `65`, `67`, `68`, `70`, `75`, `78`, `83`, `90`, `91`, `94`, `95`, `96`, `100`, `101`, `108`, `113`, `115`, `117`, `128`, `136`, `138`, `143`, `145`, `148`, `150`, `160`, `164`, `165`, `170`, `198`, `200`, `208`, `220`, `228`, `255`; 0..255. |
| 0x09 | `color[1]` | `uint8_t` | Target green level; 0 contributes none of this color. | `0`, `1`, `2`, `3`, `4`, `5`, `6`, `7`, `8`, `16`, `20`, `27`, `30`, `40`, `48`, `50`, `64`, `65`, `67`, `68`, `70`, `75`, `78`, `80`, `82`, `84`, `90`, `91`, `95`, `96`, `100`, `105`, `110`, `111`, `113`, `117`, `120`, `126`, `128`, `132`, `135`, `140`, `158`, `178`, `180`, `181`, `192`, `200`, `228`, `235`, `238`, `255`; 0..255. |
| 0x0A | `color[2]` | `uint8_t` | Target blue level; 0 contributes none of this color. | `0`, `2`, `3`, `4`, `6`, `7`, `8`, `10`, `13`, `16`, `25`, `43`, `48`, `50`, `64`, `65`, `67`, `68`, `69`, `72`, `75`, `76`, `78`, `80`, `86`, `88`, `90`, `95`, `96`, `97`, `98`, `100`, `110`, `120`, `124`, `125`, `128`, `141`, `148`, `150`, `158`, `160`, `168`, `175`, `180`, `200`, `205`, `218`, `228`, `255`; 0..255. |
| 0x0B | `color[3]` | `uint8_t` | Target alpha level; 0 is transparent. | `0`, `10`, `40`, `60`, `64`, `70`, `78`, `100`, `125`, `128`; 0..255. |

#### 0x11: First actor approaches second

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `speed` | `float` | Approach or backward-jump speed | No records in the files. |
| variable | `storedBytes` | `uint8_t[]` | Retained bytes at +0x0C through encoded record end. Loader copies them, but no timeline reader consumes them. Closed opcode and callee chains pass only named arguments or bounded subrecords to later tasks; skipped bytes never reach runtime fields or external APIs. No corpus records exist for this opcode; this states decoder behavior for an overlong record, not an observed tail length. | No records in the files. |

#### 0x12: First actor jumps backward

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `speed` | `float` | Approach or backward-jump speed | No records in the files. |
| variable | `storedBytes` | `uint8_t[]` | Retained bytes at +0x0C through encoded record end. Loader copies them, but no timeline reader consumes them. Closed opcode and callee chains pass only named arguments or bounded subrecords to later tasks; skipped bytes never reach runtime fields or external APIs. No corpus records exist for this opcode; this states decoder behavior for an overlong record, not an observed tail length. | No records in the files. |

#### 0x13: Second actor approaches first

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `speed` | `float` | Approach or backward-jump speed | No records in the files. |
| variable | `storedBytes` | `uint8_t[]` | Retained bytes at +0x0C through encoded record end. Loader copies them, but no timeline reader consumes them. Closed opcode and callee chains pass only named arguments or bounded subrecords to later tasks; skipped bytes never reach runtime fields or external APIs. No corpus records exist for this opcode; this states decoder behavior for an overlong record, not an observed tail length. | No records in the files. |

#### 0x14: Second actor jumps backward

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `speed` | `float` | Approach or backward-jump speed | No records in the files. |
| variable | `storedBytes` | `uint8_t[]` | Retained bytes at +0x0C through encoded record end. Loader copies them, but no timeline reader consumes them. Closed opcode and callee chains pass only named arguments or bounded subrecords to later tasks; skipped bytes never reach runtime fields or external APIs. No corpus records exist for this opcode; this states decoder behavior for an overlong record, not an observed tail length. | No records in the files. |

#### 0x19: Invoke actor magic action

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `actionIndex` | `uint32_t` | Task-resource number minus 2800; starts that resource's `main` timeline on the first actor. | All values in the files follow; The client adds 2800 to any value. |

**`actionIndex` values**

| Value | Meaning | Records |
|---|---|---|
| `600` | Start `main` in resource 3400 (`ROM/97/97.DAT`). | 2 |
| `601` | Start `main` in resource 3401 (`ROM/97/98.DAT`). | 2 |
| `602` | Start `main` in resource 3402 (`ROM/97/99.DAT`). | 2 |
| `603` | Start `main` in resource 3403 (`ROM/97/100.DAT`). | 2 |
| `604` | Start `main` in resource 3404 (`ROM/97/101.DAT`). | 2 |
| `605` | Start `main` in resource 3405 (`ROM/97/102.DAT`). | 5 |
| `606` | Start `main` in resource 3406 (`ROM/97/103.DAT`). | 2 |
| `607` | Start `main` in resource 3407 (`ROM/97/104.DAT`). | 2 |
| `608` | Start `main` in resource 3408 (`ROM/97/105.DAT`). | 6 |
| `609` | Start `main` in resource 3409 (`ROM/97/106.DAT`). | 4 |
| `610` | Start `main` in resource 3410 (`ROM/97/107.DAT`). | 4 |
| `611` | Start `main` in resource 3411 (`ROM/97/108.DAT`). | 4 |
| `612` | Start `main` in resource 3412 (`ROM/97/109.DAT`). | 4 |
| `613` | Start `main` in resource 3413 (`ROM/97/110.DAT`). | 10 |
| `614` | Start `main` in resource 3414 (`ROM/97/111.DAT`). | 4 |
| `615` | Start `main` in resource 3415 (`ROM/97/112.DAT`). | 4 |
| `616` | Start `main` in resource 3416 (`ROM/97/113.DAT`). | 1 |
| `617` | Start `main` in resource 3417 (`ROM/97/114.DAT`). | 1 |
| `618` | Start `main` in resource 3418 (`ROM/159/62.DAT`). | 2 |
| `619` | Start `main` in resource 3419 (`ROM/159/63.DAT`). | 4 |
| `620` | Start `main` in resource 3420 (`ROM/363/23.DAT`). | 1 |
| `621` | Start `main` in resource 3421 (`ROM/238/48.DAT`). | 1 |
| `622` | Start `main` in resource 3422 (`ROM/238/49.DAT`). | 2 |
| `623` | Start `main` in resource 3423 (`ROM/238/50.DAT`). | 1 |
| `624` | Start `main` in resource 3424 (`ROM/238/51.DAT`). | 2 |
| `625` | Start `main` in resource 3425 (`ROM/313/73.DAT`). | 2 |
| `626` | Start `main` in resource 3426 (`ROM/313/74.DAT`). | 2 |
| `627` | Start `main` in resource 3427 (`ROM/317/122.DAT`). | 1 |
| `628` | Start `main` in resource 3428 (`ROM/317/123.DAT`). | 2 |
| `629` | Start `main` in resource 3429 (`ROM/363/24.DAT`). | 2 |
| `921` | Start `main` in resource 3721 (`ROM/310/110.DAT`). | 122 |
| `922` | Start `main` in resource 3722 (`ROM/310/111.DAT`). | 122 |

Resource numbers are [catalogue file IDs](../Catalog/README.md); for example, `600` requests resource 3400 and `921` requests resource 3721.

#### 0x1A: Find or create named actor and place it

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `actorName` | `char[]` | NUL-terminated actor name | No records in the files; ASCII bytes through record end. |
| 0x18 | `position[0]` | `float` | Actor position | No records in the files. |
| 0x1C | `position[1]` | `float` | Actor position | No records in the files. |
| 0x20 | `position[2]` | `float` | Actor position | No records in the files. |
| 0x24 | `yaw` | `float` | Actor yaw | No records in the files. |
| 0x28 | `characterNumber` | `int32_t` | Model resource selector | No records in the files. |
| variable | `storedBytes` | `uint8_t[]` | Remaining byte span has no independently established field purpose. Preserve the original bytes, including the NUL-terminated actor-name representation. | No records in the files. |

#### 0x1B: Bind first actor by name

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `actorName` | `char[]` | NUL-terminated actor name through record end | No records in the files; ASCII bytes through record end. |
| variable | `storedBytes` | `uint8_t[]` | Remaining byte span has no independently established field purpose. Preserve the original bytes, including the NUL-terminated actor-name representation. | No records in the files. |

#### 0x1C: Bind second actor by name

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `actorName` | `char[]` | NUL-terminated actor name through record end | No records in the files; ASCII bytes through record end. |
| variable | `storedBytes` | `uint8_t[]` | Remaining byte span has no independently established field purpose. Preserve the original bytes, including the NUL-terminated actor-name representation. | No records in the files. |

#### 0x1D: Move lift to scheduled floor

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `stored08` | `uint8_t[]` | Retained bytes at +0x08..+0x17. Loader copies them, but no timeline reader consumes them. Closed opcode and callee chains pass only named arguments or bounded subrecords to later tasks; skipped bytes never reach runtime fields or external APIs. | `16`; bytes per record. Byte values: `0`. |

#### 0x1E: Stop generator

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `resourceTag` | `uint32_t` | Four raw bytes naming a [effect generator](Chunk_05.md). | 13168 to 2054318443 as a four-byte identifier; 6,615 distinct values; step 1. |
| 0x0C | `resourceCache` | `uint32_t` | Resolved resource handle after loading | `0`; runtime. |

Resource-name examples in the files: `vsng` (`1735291766`), `tb01` (`825254516`).

#### 0x1F: Run timed first-actor action

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `stored08` | `uint8_t[]` | Retained bytes at +0x08..+0x0B. Loader copies them, but no timeline reader consumes them. Closed opcode and callee chains pass only named arguments or bounded subrecords to later tasks; skipped bytes never reach runtime fields or external APIs. | `4`; bytes per record. Byte values: `0`. |

#### 0x20: Run timed second-actor action

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `stored08` | `uint8_t[]` | Retained bytes at +0x08..+0x0B. Loader copies them, but no timeline reader consumes them. Closed opcode and callee chains pass only named arguments or bounded subrecords to later tasks; skipped bytes never reach runtime fields or external APIs. | `4`; bytes per record. Byte values: `0`, `20`, `65`, `239`, `254`, `255`. |

#### 0x21: Play damage motion selected by battle damage tier

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `weight` | `float` | Contribution of the reaction; 1 = full weight before battle damage scaling. | `0.2`, `0.3`, `0.5`, `1`; multiplier. |
| 0x0C | `speed` | `float` | Playback multiplier; 1 = normal speed, 2 = twice normal speed. | `1`, `2`; multiplier. |
| 0x10 | `loopCount` | `int32_t` | Playback count; 1 plays once, 0 repeats indefinitely. The queue stores the low byte as signed; negative counts stop advancement. | `1`, `2`; count. |
| 0x14 | `blendIn` | `float` | Frames to blend into this motion; 0 uses 1 frame. | `1`, `2`, `24`; frames. |
| 0x18 | `returnToIdle` | `float` | Frames to blend back to idle; negative values use 1 frame. | `10`, `24`, `28`, `32`; frames. |
| 0x1C | `direction` | `int32_t` | Choose the front or back damage-reaction motion. | The client accepts the values below; other nonzero values act as 1. |
| 0x20 | `stored20` | `uint8_t[]` | Retained bytes at +0x20..+0x23. Loader copies them, but no timeline reader consumes them. Closed opcode and callee chains pass only named arguments or bounded subrecords to later tasks; skipped bytes never reach runtime fields or external APIs. | `4`; bytes per record. Byte values: `0`. |

**`direction` values**

| Value | Meaning | Records |
|---|---|---|
| `0` | Choose front/back from the other actor when stationary; front when moving. | 3,769 |
| `1` | Front damage reaction. | 5 |
| `2` | Back damage reaction. | 2 |
| `Other signed values` | Front damage reaction. | 0 |

#### 0x22: Create first attachment doll with registration

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `stored08` | `uint8_t[]` | Retained bytes at +0x08..+0x0B. Loader copies them, but no timeline reader consumes them. Closed opcode and callee chains pass only named arguments or bounded subrecords to later tasks; skipped bytes never reach runtime fields or external APIs. | `4`; bytes per record. Byte values: `0`, `2`, `15`, `16`, `249`. |

#### 0x23: Create second attachment doll with registration

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `stored08` | `uint8_t[]` | Retained bytes at +0x08..+0x0B. Loader copies them, but no timeline reader consumes them. Closed opcode and callee chains pass only named arguments or bounded subrecords to later tasks; skipped bytes never reach runtime fields or external APIs. | `4`; bytes per record. Byte values: `0`. |

#### 0x25: Play battle-selected damage motion on peer

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `weight` | `float` | Contribution of the reaction; 1 = full weight before battle damage scaling. | 0.1 to 1 multiplier; 136 distinct values. |
| 0x0C | `speed` | `float` | Playback multiplier; 1 = normal speed, 2 = twice normal speed. | 52 distinct stored values, rounded: `0.3`, `0.310001`, `0.380001`, `0.4`, `0.430001`, `0.49`, `0.6`, `0.63`, `0.64`, `0.65`, `0.66`, `0.67`, `0.68`, `0.69`, `0.7`, `0.71`, `0.72`, `0.73`, `0.75`, `0.77`, `0.78`, `0.799999`, `0.8`, `0.81`, `0.83`, `0.84`, `0.85`, `0.86`, `0.87`, `0.88`, `0.89`, `0.9`, `0.91`, `0.92`, `0.93`, `0.94`, `0.95`, `0.96`, `0.97`, `1`, `1.8`, `2`; multiplier. |
| 0x10 | `loopCount` | `int32_t` | Playback count; 1 plays once, 0 repeats indefinitely. The queue stores the low byte as signed; negative counts stop advancement. | `1`, `2`, `3`, `4`, `6`, `8`, `10`; count. |
| 0x14 | `blendIn` | `float` | Frames to blend into this motion; 0 uses 1 frame. | `1`, `2`, `3`, `4`, `5`, `6`, `7`, `8`, `10`, `11`, `12`, `14`, `15`, `16`, `18`, `19.6`, `20`, `21`, `23`, `24`, `28`, `30`, `31`; frames. |
| 0x18 | `returnToIdle` | `float` | Frames to blend back to idle; negative values use 1 frame. | 50 distinct stored values, rounded: `5`, `8`, `10`, `11`, `12`, `13`, `14`, `15`, `16`, `18`, `20`, `21`, `22`, `23`, `24`, `25`, `26`, `27`, `28`, `29`, `30`, `31`, `32`, `33`, `34`, `35`, `36`, `37`, `38`, `39`, `40`, `41`, `42`, `43`, `44`, `45`, `46`, `47`, `48`, `49`, `50`, `52`, `53`, `54`, `55`, `56`, `58`, `60`; frames. |
| 0x1C | `direction` | `int32_t` | Choose the front or back damage-reaction motion. | The client accepts the values below; other nonzero values act as 1. |
| 0x20 | `stored20` | `uint8_t[]` | Retained bytes at +0x20..+0x23. Loader copies them, but no timeline reader consumes them. Closed opcode and callee chains pass only named arguments or bounded subrecords to later tasks; skipped bytes never reach runtime fields or external APIs. | `4`; bytes per record. Byte values: `0`. |

**`direction` values**

| Value | Meaning | Records |
|---|---|---|
| `0` | Choose front/back from the other actor when stationary; front when moving. | 5,375 |
| `1` | Front damage reaction. | 1,066 |
| `2` | Back damage reaction. | 927 |
| `Other signed values` | Front damage reaction. | 0 |

#### 0x26: Drive first actor along path

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `resourceTag` | `uint32_t` | Four raw bytes naming a [path](Chunk_3E.md). | No records in the files. |
| 0x0C | `resourceCache` | `uint32_t` | Resolved path resource handle | No records in the files. |
| 0x10 | `pathFlags` | `uint32_t` | Packed path-drive controls | Bit flags: each number is the sum of the masks of the bits that are on. See the bits below. |
| 0x14 | `pathSelector` | `uint32_t` | Shape of progress along the [path](Chunk_3E.md), or the name of a [curve](Chunk_19.md). | The client accepts 0..6 and four-byte curve names above 6; meanings and record counts follow. |
| 0x18 | `yawOffset` | `float` | Extra path-facing yaw | No records in the files. |
| 0x1C | `stored` | `uint32_t` | Retained bytes at +0x1C..+0x1F. Loader copies them, but no timeline reader consumes them. Closed opcode and callee chains pass only named arguments or bounded subrecords to later tasks; skipped bytes never reach runtime fields or external APIs. | No records in the files. |
| 0x20 | `curveCache` | `uint32_t` | Resolved curve resource handle | No records in the files. |
| variable | `storedBytes` | `uint8_t[]` | Retained bytes at +0x24 through encoded record end. Loader copies them, but no timeline reader consumes them. Closed opcode and callee chains pass only named arguments or bounded subrecords to later tasks; skipped bytes never reach runtime fields or external APIs. No corpus records exist for this opcode; this states decoder behavior for an overlong record, not an observed tail length. | No records in the files. |

| Bit | Mask | Meaning | Records set |
|---|---|---|---|
| 0 | `0x00000001` | Absolute positions; clear applies path deltas to actor position. | 0 |
| 1 | `0x00000002` | Facing-mode bit 0; either facing bit enables rotation along the path. | 0 |
| 2 | `0x00000004` | Facing-mode bit 1; enables yaw and suppresses pitch calculation. | 0 |
| 3 | `0x00000008` | Reverse normalized path progress. | 0 |
| 4 | `0x00000010` | Combined with bits 4..7 into a boolean passed as the final path-task constructor argument. That argument is ignored; it changes no stored path state or movement. | 0 |
| 5 | `0x00000020` | Combined with bits 4..7 into a boolean passed as the final path-task constructor argument. That argument is ignored; it changes no stored path state or movement. | 0 |
| 6 | `0x00000040` | Combined with bits 4..7 into a boolean passed as the final path-task constructor argument. That argument is ignored; it changes no stored path state or movement. | 0 |
| 7 | `0x00000080` | Combined with bits 4..7 into a boolean passed as the final path-task constructor argument. That argument is ignored; it changes no stored path state or movement. | 0 |
| 8..31 | `0xFFFFFF00` | Bits 8..31 are excluded from every path flag extraction. Constructor receives only bit 0, bits 1..2, bit 3 and boolean bits 4..7; these upper bits cannot enter stored path state. | 0 |

No records in the files. The same masks apply as in opcode 0x27.

Here `t = remaining duration / original duration`; bit 3 replaces t with 1 - t.

**`pathSelector` values**

| Value | Meaning | Records |
|---|---|---|
| `0` | Linear progress: use t unchanged. | 0 |
| `1` | Sine quarter-wave: sin(pi * t / 2). | 0 |
| `2` | Cosine quarter-wave: 1 - cos(pi * t / 2). | 0 |
| `3` | Piecewise sine: sin(pi * t) / 2 when 2 * pi * t <= 0.5; otherwise 1 - sin(pi * t) / 2. | 0 |
| `4` | Smooth cosine ramp: (1 - cos(pi * t)) / 2. | 0 |
| `5` | Linear progress without looking up an external curve. | 0 |
| `6` | Linear progress with the stored curve cache; zero cache means no external curve. | 0 |
| `7..4294967295` | Name of a type-0x19 curve; sample its spline to reshape progress. | 0 |

**`facing mode (pathFlags bits 1..2)` values**

| Value | Meaning | Records |
|---|---|---|
| `0` | Keep the actor's rotation. | 0 |
| `1` | Face the path with yaw and pitch. | 0 |
| `2` | Set yaw from the path; pitch is not calculated. | 0 |
| `3` | Set yaw from the path; pitch is not calculated. | 0 |

#### 0x27: Drive second actor along path

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `resourceTag` | `uint32_t` | Four raw bytes naming a [path](Chunk_3E.md). | 37 distinct values in the files. |
| 0x0C | `resourceCache` | `uint32_t` | Resolved path resource handle | `0`; runtime. |
| 0x10 | `pathFlags` | `uint32_t` | Packed path-drive controls | Bit flags: each number is the sum of the masks of the bits that are on. See the bits below. |
| 0x14 | `pathSelector` | `uint32_t` | Shape of progress along the [path](Chunk_3E.md), or the name of a [curve](Chunk_19.md). | The client accepts 0..6 and four-byte curve names above 6; meanings and record counts follow. |
| 0x18 | `yawOffset` | `float` | Extra path-facing yaw | `-3.1415` (-180 degrees), `-1.57075` (-90 degrees), `-3.34531e-06`, `-8.27014e-07`, `-7.45058e-09`, `0` (0 degrees), `5.61224e-09`, `1.30629e-08`, `7.97069e-08`, `9.76163e-08`, `1.18892e-07`, `0.06283`, `0.0698111` (4 degrees), `1.57075` (90 degrees), `3.1415` (180 degrees); radians. |
| 0x1C | `stored` | `uint32_t` | Retained bytes at +0x1C..+0x1F. Loader copies them, but no timeline reader consumes them. Closed opcode and callee chains pass only named arguments or bounded subrecords to later tasks; skipped bytes never reach runtime fields or external APIs. | `0`, `30879360`; stored. |
| 0x20 | `curveCache` | `uint32_t` | Resolved curve resource handle | `0`; runtime. |
| 0x24 | `stored24` | `uint8_t[]` | Retained bytes at +0x24..+0x27. Loader copies them, but no timeline reader consumes them. Closed opcode and callee chains pass only named arguments or bounded subrecords to later tasks; skipped bytes never reach runtime fields or external APIs. | `4`; bytes per record. Byte values: `0`. |

**`resourceTag` values**

| Value | Meaning | Records |
|---|---|---|
| `811693168` | [Path](Chunk_3E.md) named `pta0`. | 3 |
| `811758704` | [Path](Chunk_3E.md) named `ptb0`. | 3 |
| `811824240` | [Path](Chunk_3E.md) named `ptc0`. | 2 |
| `812872816` | [Path](Chunk_3E.md) named `pts0`. | 1 |
| `812938352` | [Path](Chunk_3E.md) named `ptt0`. | 1 |
| `813003888` | [Path](Chunk_3E.md) named `ptu0`. | 1 |
| `813069424` | [Path](Chunk_3E.md) named `ptv0`. | 1 |
| `828470384` | [Path](Chunk_3E.md) named `pta1`. | 2 |
| `828535920` | [Path](Chunk_3E.md) named `ptb1`. | 4 |
| `828601456` | [Path](Chunk_3E.md) named `ptc1`. | 2 |
| `829650032` | [Path](Chunk_3E.md) named `pts1`. | 1 |
| `829710704` | [Path](Chunk_3E.md) named `pat1`. | 8 |
| `829715568` | [Path](Chunk_3E.md) named `ptt1`. | 1 |
| `829781104` | [Path](Chunk_3E.md) named `ptu1`. | 1 |
| `829846640` | [Path](Chunk_3E.md) named `ptv1`. | 1 |
| `845247600` | [Path](Chunk_3E.md) named `pta2`. | 3 |
| `845313136` | [Path](Chunk_3E.md) named `ptb2`. | 3 |
| `845378672` | [Path](Chunk_3E.md) named `ptc2`. | 3 |
| `846427248` | [Path](Chunk_3E.md) named `pts2`. | 1 |
| `846487920` | [Path](Chunk_3E.md) named `pat2`. | 9 |
| `846492784` | [Path](Chunk_3E.md) named `ptt2`. | 1 |
| `846558320` | [Path](Chunk_3E.md) named `ptu2`. | 1 |
| `846623856` | [Path](Chunk_3E.md) named `ptv2`. | 1 |
| `862024816` | [Path](Chunk_3E.md) named `pta3`. | 2 |
| `862090352` | [Path](Chunk_3E.md) named `ptb3`. | 2 |
| `862155888` | [Path](Chunk_3E.md) named `ptc3`. | 3 |
| `863265136` | [Path](Chunk_3E.md) named `pat3`. | 2 |
| `880042352` | [Path](Chunk_3E.md) named `pat4`. | 1 |
| `896819568` | [Path](Chunk_3E.md) named `pat5`. | 2 |
| `913596784` | [Path](Chunk_3E.md) named `pat6`. | 1 |
| `930374000` | [Path](Chunk_3E.md) named `pat7`. | 1 |
| `947151216` | [Path](Chunk_3E.md) named `pat8`. | 2 |
| `1701079411` | [Path](Chunk_3E.md) named `side`. | 4 |
| `1701670755` | [Path](Chunk_3E.md) named `come`. | 4 |
| `1752457584` | [Path](Chunk_3E.md) named `path`. | 10 |
| `1885956211` | [Path](Chunk_3E.md) named `ship`. | 12 |
| `1936941424` | [Path](Chunk_3E.md) named `pass`. | 1 |

| Total | Bits it contains | Records |
|---|---|---|
| `1` | `0x00000001` | 17 |
| `3` | `0x00000001` + `0x00000002` | 31 |
| `9` | `0x00000001` + `0x00000008` | 18 |
| `11` | `0x00000001` + `0x00000002` + `0x00000008` | 35 |

| Bit | Mask | Meaning | Records set |
|---|---|---|---|
| 0 | `0x00000001` | Absolute positions; clear applies path deltas to actor position. | 101 |
| 1 | `0x00000002` | Facing-mode bit 0; either facing bit enables rotation along the path. | 66 |
| 2 | `0x00000004` | Facing-mode bit 1; enables yaw and suppresses pitch calculation. | 0 |
| 3 | `0x00000008` | Reverse normalized path progress. | 53 |
| 4 | `0x00000010` | Combined with bits 4..7 into a boolean passed as the final path-task constructor argument. That argument is ignored; it changes no stored path state or movement. | 0 |
| 5 | `0x00000020` | Combined with bits 4..7 into a boolean passed as the final path-task constructor argument. That argument is ignored; it changes no stored path state or movement. | 0 |
| 6 | `0x00000040` | Combined with bits 4..7 into a boolean passed as the final path-task constructor argument. That argument is ignored; it changes no stored path state or movement. | 0 |
| 7 | `0x00000080` | Combined with bits 4..7 into a boolean passed as the final path-task constructor argument. That argument is ignored; it changes no stored path state or movement. | 0 |
| 8..31 | `0xFFFFFF00` | Bits 8..31 are excluded from every path flag extraction. Constructor receives only bit 0, bits 1..2, bit 3 and boolean bits 4..7; these upper bits cannot enter stored path state. | 0 |

Path yaw offsets include -3.1415 = -180 degrees, -1.57075 = -90 degrees, and 0.0698111 = 4 degrees.

For example, `1` = `0x00000001`.

Here `t = remaining duration / original duration`; bit 3 replaces t with 1 - t.

**`pathSelector` values**

| Value | Meaning | Records |
|---|---|---|
| `0` | Linear progress: use t unchanged. | 15 |
| `1` | Sine quarter-wave: sin(pi * t / 2). | 26 |
| `2` | Cosine quarter-wave: 1 - cos(pi * t / 2). | 26 |
| `3` | Piecewise sine: sin(pi * t) / 2 when 2 * pi * t <= 0.5; otherwise 1 - sin(pi * t) / 2. | 0 |
| `4` | Smooth cosine ramp: (1 - cos(pi * t)) / 2. | 34 |
| `5` | Linear progress without looking up an external curve. | 0 |
| `6` | Linear progress with the stored curve cache; zero cache means no external curve. | 0 |
| `7..4294967295` | Name of a type-0x19 curve; sample its spline to reshape progress. | 0 |

**`facing mode (pathFlags bits 1..2)` values**

| Value | Meaning | Records |
|---|---|---|
| `0` | Keep the actor's rotation. | 35 |
| `1` | Face the path with yaw and pitch. | 66 |
| `2` | Set yaw from the path; pitch is not calculated. | 0 |
| `3` | Set yaw from the path; pitch is not calculated. | 0 |

#### 0x28: Select and play system motion

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `blendIn` | `float` | Frames to blend into the selected system motion; 0 uses 1 frame. | 42 distinct stored values, rounded: `0`, `1`, `4`, `6`, `8`, `9`, `10`, `12`, `14`, `15`, `16`, `17`, `18`, `19`, `20`, `21`, `22`, `24`, `25`, `26`, `27`, `28`, `30`, `31`, `32`, `34`, `35`, `36`, `37`, `38`, `40`, `41`, `42`, `43`, `45`, `46`, `50`, `57`, `60`; frames. |

#### 0x29: Fade first actor color

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `targetColor` | `uint32_t` | Actor target color in BGRA byte order | 0 to 2164260863 color; 138 distinct values; step 1. |
| 0x0C | `stored0C` | `uint8_t[]` | Retained bytes at +0x0C..+0x0F. Loader copies them, but no timeline reader consumes them. Closed opcode and callee chains pass only named arguments or bounded subrecords to later tasks; skipped bytes never reach runtime fields or external APIs. | `4`; bytes per record. Byte values: `0`. |

#### 0x2A: Fade second actor color

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `targetColor` | `uint32_t` | Actor target color in BGRA byte order | 0 to 2164260863 color; 232 distinct values; step 1. |
| 0x0C | `stored0C` | `uint8_t[]` | Retained bytes at +0x0C..+0x0F. Loader copies them, but no timeline reader consumes them. Closed opcode and callee chains pass only named arguments or bounded subrecords to later tasks; skipped bytes never reach runtime fields or external APIs. | `4`; bytes per record. Byte values: `0`. |

#### 0x2B: Process next battle message

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `stored08` | `uint8_t[]` | Retained bytes at +0x08..+0x0B. Loader copies them, but no timeline reader consumes them. Closed opcode and callee chains pass only named arguments or bounded subrecords to later tasks; skipped bytes never reach runtime fields or external APIs. | `4`; bytes per record. Byte values: `0`. |

#### 0x2C: Start afterimage trail

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `resourceTag` | `uint32_t` | Four raw bytes naming a [afterimage motion](Chunk_54.md). | 1060122672 to 1064199540 as a four-byte identifier; 107 distinct values; step 1. |
| 0x0C | `storedSelection` | `uint32_t` | Going by the original PS2 source, this is IdleKickResourceTag::res, the resource-pointer/cache word in the shared resource-selection prefix. The afterimage handler resolves its resource into a local handle instead of using this word. | 26914528 to 34873872 stored; 423 distinct values; step 16. |
| 0x10 | `firstColor[0]` | `uint8_t` | First edge red level; 0 contributes none of this color. | `0`, `8`, `28`, `38`, `48`, `58`, `68`, `78`, `88`, `98`, `108`, `118`, `128`, `132`, `138`, `148`, `158`, `168`, `188`, `195`, `198`, `208`, `235`, `255`; 0..255. |
| 0x11 | `firstColor[1]` | `uint8_t` | First edge green level; 0 contributes none of this color. | `0`, `18`, `28`, `35`, `38`, `48`, `58`, `59`, `68`, `78`, `80`, `82`, `88`, `94`, `98`, `100`, `108`, `118`, `120`, `128`, `138`, `145`, `148`, `155`, `158`, `168`, `178`, `188`, `205`, `215`, `225`, `255`; 0..255. |
| 0x12 | `firstColor[2]` | `uint8_t` | First edge blue level; 0 contributes none of this color. | `0`, `8`, `28`, `38`, `48`, `58`, `60`, `68`, `70`, `78`, `80`, `81`, `85`, `88`, `90`, `98`, `108`, `118`, `125`, `128`, `138`, `145`, `148`, `158`, `168`, `178`, `188`, `195`, `198`, `205`, `208`, `255`; 0..255. |
| 0x13 | `firstColor[3]` | `uint8_t` | First edge alpha level; 0 is transparent. | `32`, `34`, `42`, `50`, `64`, `68`, `76`, `84`, `96`, `104`, `124`, `128`; 0..255. |
| 0x14 | `secondColor[0]` | `uint8_t` | Second edge red level; 0 contributes none of this color. | `0`, `18`, `38`, `48`, `58`, `68`, `78`, `80`, `88`, `98`, `108`, `118`, `128`, `138`, `148`, `158`, `178`, `198`, `208`, `218`, `235`, `248`, `255`; 0..255. |
| 0x15 | `secondColor[1]` | `uint8_t` | Second edge green level; 0 contributes none of this color. | `0`, `8`, `18`, `28`, `30`, `38`, `58`, `68`, `78`, `88`, `98`, `100`, `108`, `118`, `125`, `128`, `138`, `148`, `155`, `158`, `168`, `198`, `215`, `225`, `255`; 0..255. |
| 0x16 | `secondColor[2]` | `uint8_t` | Second edge blue level; 0 contributes none of this color. | `0`, `18`, `28`, `48`, `58`, `60`, `68`, `70`, `78`, `80`, `88`, `98`, `108`, `118`, `125`, `128`, `138`, `148`, `158`, `168`, `178`, `188`, `195`, `205`, `208`, `228`, `238`, `255`; 0..255. |
| 0x17 | `secondColor[3]` | `uint8_t` | Second edge alpha level; 0 is transparent. | `0`, `10`, `16`, `34`, `58`; 0..255. |
| 0x18 | `firstFade[0]` | `float` | Red decrement per aging pass for both edges, after fadeDelay. | `0`, `0.5`, `1`, `2`, `3`, `4`, `5`; channel levels per aging pass. |
| 0x1C | `firstFade[1]` | `float` | Green decrement per aging pass for both edges, after fadeDelay. | `0`, `0.5`, `1`, `2`, `3`, `4`; channel levels per aging pass. |
| 0x20 | `firstFade[2]` | `float` | Blue decrement per aging pass for both edges, after fadeDelay. | `0`, `0.5`, `1`, `2`, `3`, `4`, `5`; channel levels per aging pass. |
| 0x24 | `firstFade[3]` | `float` | Alpha decrement per aging pass for the first edge. | `0`, `1`, `2`, `3`, `4`; channel levels per aging pass. |
| 0x28 | `secondFade[0]` | `float` | Second-edge red fade coefficient, copied into runtime secondColorFade. Trail aging subtracts firstFade RGB from both edges; only secondFade alpha controls the second edge independently. | `0`, `0.2`, `3`; stored value. |
| 0x2C | `secondFade[1]` | `float` | Second-edge green fade coefficient, copied into runtime secondColorFade. Trail aging subtracts firstFade RGB from both edges; only secondFade alpha controls the second edge independently. | `0`, `0.02`, `0.2`, `3`; stored value. |
| 0x30 | `secondFade[2]` | `float` | Second-edge blue fade coefficient, copied into runtime secondColorFade. Trail aging subtracts firstFade RGB from both edges; only secondFade alpha controls the second edge independently. | `0`, `0.1`, `3`; stored value. |
| 0x34 | `secondFade[3]` | `float` | Alpha decrement per aging pass for the second edge. | `0`, `1.4013e-45`, `1`, `2`, `3`, `8`, `10`; channel levels per aging pass. |
| 0x38 | `firstPull` | `float` | First edge pull distance | `0.001`, `0.2`; world units. |
| 0x3C | `secondPull` | `float` | Second edge pull distance | 35 distinct stored values, rounded: `0`, `0.005`, `0.00999999`, `0.01`, `0.015`, `0.02`, `0.025`, `0.03`, `0.05`, `0.06`; world units. |
| 0x40 | `fadeDelay` | `float` | Fade countdown | `0`, `0.1`, `5`, `10`, `14`, `20`, `30`, `40`, `60`, `80`, `90`, `100`, `120`; frames. |
| 0x44 | `distortion` | `int32_t` | Zero draws one edge-to-edge strip; nonzero draws two strips meeting at their midpoint. | `0` (1,950), `1` (380); boolean. |
| 0x48 | `distortionOffset[0]` | `float` | Going by the original PS2 source, X component of KzAfterImage::distortionOfs. Current handler reads it and copies it into CYyAfterImage::distortionOffset. Current draw branches on distortionEnabled, but no displayed displacement from this stored vector was established. | 8 distinct stored values, rounded: `0`, `0.09`, `0.1`, `0.12`, `0.2`, `0.3`, `0.4`; stored value. |
| 0x4C | `distortionOffset[1]` | `float` | Going by the original PS2 source, Y component of KzAfterImage::distortionOfs. Current handler reads it and copies it into CYyAfterImage::distortionOffset. Current draw branches on distortionEnabled, but no displayed displacement from this stored vector was established. | 8 distinct stored values, rounded: `0`, `0.09`, `0.1`, `0.12`, `0.2`, `0.3`, `0.4`; stored value. |
| 0x50 | `distortionOffset[2]` | `float` | Going by the original PS2 source, Z component of KzAfterImage::distortionOfs. Current handler reads it and copies it into CYyAfterImage::distortionOffset. Current draw branches on distortionEnabled, but no displayed displacement from this stored vector was established. | `0`, `0.1`, `0.13`, `0.2`, `0.3`; stored value. |
| 0x54 | `storedCheck` | `uint16_t` | Retained bytes at +0x54..+0x55. Loader copies them, but no timeline reader consumes them. Closed opcode and callee chains pass only named arguments or bounded subrecords to later tasks; skipped bytes never reach runtime fields or external APIs. | `0`; stored. |
| 0x56 | `playbackPercent` | `uint16_t` | Base playback factor is value / 200, or 0.5 for zero; final factor also uses frameCount and duration. | `0` = base factor 0.5 (594); `100` = base factor 0.5 (1,736). The client accepts other nonzero codes as value / 200 (0 records); unitless. |

Final trail playback rate is `2 * frameCount / max(duration, 1) * baseFactor`.
Here frameCount comes from the linked [afterimage motion](Chunk_54.md).
An aging pass shrinks both edges and subtracts color levels; catch-up sampling can run several passes in one update.

Resource-name examples in the files: `b0a?` (`1063333986`), `b1a?` (`1063334242`).

#### 0x2D: Retire generator clones

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `resourceTag` | `uint32_t` | Four raw bytes naming a [effect generator](Chunk_05.md). | 538994035 to 2054318443 as a four-byte identifier; 1,810 distinct values; step 1. |
| 0x0C | `resourceCache` | `uint32_t` | Resolved resource handle after loading | `0`; runtime. |

Resource-name examples in the files: `gp00` (`808480871`), `fr00` (`808481382`).

#### 0x30: Start child timeline for each battle target

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `resourceTag` | `uint32_t` | Four raw bytes naming a [child timeline](Chunk_07.md). | No records in the files. |
| 0x0C | `resourceCache` | `uint32_t` | Resolved resource handle after loading | No records in the files. |
| variable | `storedBytes` | `uint8_t[]` | Retained bytes at +0x10 through encoded record end. Loader copies them, but no timeline reader consumes them. Closed opcode and callee chains pass only named arguments or bounded subrecords to later tasks; skipped bytes never reach runtime fields or external APIs. No corpus records exist for this opcode; this states decoder behavior for an overlong record, not an observed tail length. | No records in the files. |

#### 0x39: No effect

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `stored08` | `uint8_t[]` | Retained bytes at +0x08 through encoded record end. Loader copies them, but no timeline reader consumes them. Closed opcode and callee chains pass only named arguments or bounded subrecords to later tasks; skipped bytes never reach runtime fields or external APIs. | `4`, `8`; bytes per record. Byte values: `0`, `1`, `3`, `15`, `28`. |

#### 0x3B: Start retained child timeline

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `resourceTag` | `uint32_t` | Four raw bytes naming a [child timeline](Chunk_07.md). | 808464492 to 1869832567 as a four-byte identifier; 92 distinct values; step 1. |
| 0x0C | `resourceCache` | `uint32_t` | Resolved resource handle after loading | `0`; runtime. |

Resource-name examples in the files: `wash` (`1752392055`), `waso` (`1869832567`).

#### 0x3C: Start actor-resource child timeline

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `resourceTag` | `uint32_t` | Four raw bytes naming a [child timeline](Chunk_07.md). | 10 distinct values in the files. |
| 0x0C | `resourceCache` | `uint32_t` | Resolved resource handle after loading | `0`; runtime. |

**`resourceTag` values**

| Value | Meaning | Records |
|---|---|---|
| `1634101363` | Resource named `shfa`. | 1 |
| `1684104548` | Resource named `dead`. | 2 |
| `1701275763` | Resource named `shge`. | 31 |
| `1752655987` | Resource named `shwh`. | 282 |
| `1785620595` | Resource named `shnj`. | 48 |
| `1801611379` | Resource named `shbk`. | 269 |
| `1818388595` | Resource named `shbl`. | 231 |
| `1836279923` | Resource named `shsm`. | 1 |
| `1869834355` | Resource named `shso`. | 116 |
| `1953065075` | Resource named `shit`. | 131 |

#### 0x3F: Stop generator with end generator

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `resourceTag` | `uint32_t` | Four raw bytes naming a [effect generator](Chunk_05.md). | 807428401 to 2037277028 as a four-byte identifier; 1,151 distinct values; step 1. |
| 0x0C | `resourceCache` | `uint32_t` | Resolved generator handle | `0`; runtime. |
| 0x10 | `endGeneratorTag` | `uint32_t` | End generator to clone | 0 to 2036624739 as a four-byte identifier; 1,154 distinct values; step 1. |
| 0x14 | `endCache` | `uint32_t` | Resolved end generator handle | `0`; runtime. |
| 0x18 | `stored18` | `uint8_t[]` | Retained bytes at +0x18..+0x1B. Loader copies them, but no timeline reader consumes them. Closed opcode and callee chains pass only named arguments or bounded subrecords to later tasks; skipped bytes never reach runtime fields or external APIs. | `4`; bytes per record. Byte values: `0`. |

Resource-name examples in the files: `m000` (`808464493`), `m001` (`825241709`).

#### 0x40: Drive first environment-map control

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `resourceTag` | `uint32_t` | Four raw bytes naming a [texture](Chunk_20.md). | 39 distinct values in the files. |
| 0x0C | `resourceCache` | `uint32_t` | Resolved resource handle after loading | `0`; runtime. |

**`resourceTag` values**

| Value | Meaning | Records |
|---|---|---|
| `0` | With an empty cache, zero tag suppresses resource lookup, so no texture-drive task starts. An existing nonzero resource cache can still supply a texture. | 21 |
| `538980971` | Environment-map texture named `k2  `. | 5 |
| `538994037` | Environment-map texture named `ue  `. | 2 |
| `538994291` | Environment-map texture named `sf  `. | 2 |
| `538994295` | Environment-map texture named `wf  `. | 3 |
| `538995059` | Environment-map texture named `si  `. | 2 |
| `538995560` | Environment-map texture named `hk  `. | 1 |
| `538995563` | Environment-map texture named `kk  `. | 3 |
| `538996075` | Environment-map texture named `km  `. | 1 |
| `538996341` | Environment-map texture named `un  `. | 55 |
| `538996839` | Environment-map texture named `gp  `. | 5 |
| `538996840` | Environment-map texture named `hp  `. | 1 |
| `538996844` | Environment-map texture named `lp  `. | 1 |
| `538996851` | Environment-map texture named `sp  `. | 2 |
| `538996853` | Environment-map texture named `up  `. | 1 |
| `538997350` | Environment-map texture named `fr  `. | 1 |
| `538997363` | Environment-map texture named `sr  `. | 1 |
| `538997365` | Environment-map texture named `ur  `. | 2 |
| `538997621` | Environment-map texture named `us  `. | 2 |
| `538999149` | Environment-map texture named `my  `. | 1 |
| `544174695` | Environment-map texture named `gro `. | 1 |
| `825259361` | Environment-map texture named `au01`. | 7 |
| `825452901` | Environment-map texture named `ei31`. | 1 |
| `828470901` | Environment-map texture named `uva1`. | 3 |
| `828599397` | Environment-map texture named `elc1`. | 1 |
| `829584737` | Environment-map texture named `aur1`. | 8 |
| `842036577` | Environment-map texture named `au02`. | 2 |
| `845770355` | Environment-map texture named `sni2`. | 2 |
| `846361953` | Environment-map texture named `aur2`. | 1 |
| `846557806` | Environment-map texture named `nru2`. | 1 |
| `863267176` | Environment-map texture named `hit3`. | 9 |
| `879259501` | Environment-map texture named `moh4`. | 30 |
| `959985968` | Environment-map texture named `0989`. | 7 |
| `1634891105` | Environment-map texture named `aura`. | 3 |
| `1702257015` | Environment-map texture named `wave`. | 1 |
| `1768776046` | Environment-map texture named `nami`. | 11 |
| `1769103714` | Environment-map texture named `bari`. | 2 |
| `1869769075` | Environment-map texture named `siro`. | 2 |
| `1970889076` | Environment-map texture named `tayu`. | 1 |

#### 0x41: Drive second environment-map control

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `resourceTag` | `uint32_t` | Four raw bytes naming a [texture](Chunk_20.md). | 26 distinct values in the files. |
| 0x0C | `resourceCache` | `uint32_t` | Resolved resource handle after loading | `0`; runtime. |

**`resourceTag` values**

| Value | Meaning | Records |
|---|---|---|
| `0` | With an empty cache, zero tag suppresses resource lookup, so no texture-drive task starts. An existing nonzero resource cache can still supply a texture. | 21 |
| `538993513` | Environment-map texture named `ic  `. | 9 |
| `538994295` | Environment-map texture named `wf  `. | 2 |
| `538994803` | Environment-map texture named `sh  `. | 2 |
| `538996341` | Environment-map texture named `un  `. | 5 |
| `538996843` | Environment-map texture named `kp  `. | 2 |
| `538996851` | Environment-map texture named `sp  `. | 2 |
| `538997359` | Environment-map texture named `or  `. | 1 |
| `538997864` | Environment-map texture named `ht  `. | 5 |
| `538997869` | Environment-map texture named `mt  `. | 4 |
| `538998123` | Environment-map texture named `ku  `. | 1 |
| `538998133` | Environment-map texture named `uu  `. | 1 |
| `538999149` | Environment-map texture named `my  `. | 6 |
| `538999411` | Environment-map texture named `sz  `. | 1 |
| `540110443` | Environment-map texture named `kn1 `. | 6 |
| `825323624` | Environment-map texture named `hp11`. | 10 |
| `825373240` | Environment-map texture named `8221`. | 14 |
| `825438772` | Environment-map texture named `4231`. | 14 |
| `829581683` | Environment-map texture named `sir1`. | 1 |
| `842085429` | Environment-map texture named `5412`. | 14 |
| `909210722` | Environment-map texture named `bt16`. | 5 |
| `1734962288` | Environment-map texture named `plig`. | 1 |
| `1768776046` | Environment-map texture named `nami`. | 6 |
| `1869769075` | Environment-map texture named `siro`. | 8 |
| `1953065079` | Environment-map texture named `whit`. | 2 |
| `1970889076` | Environment-map texture named `tayu`. | 2 |

#### 0x42: Fade texture U offset

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `targetOffset` | `float` | Target texture-coordinate offset; 1 = one texture width (U) or height (V). | 47 distinct stored values, rounded: `-2`, `-1.5`, `-1.4`, `-1.1`, `-1.06`, `-1`, `-0.3`, `-0.1`, `0`, `0.27`, `0.3`, `0.35`, `0.4`, `0.47`, `0.5`, `0.509999`, `0.589999`, `0.599999`, `0.6`, `0.7`, `0.8`, `0.809999`, `0.9`, `0.919999`, `1`, `1.33`, `1.5`, `1.6`, `1.8`, `3`; UV units. |
| 0x0C | `stored0C` | `uint8_t[]` | Retained bytes at +0x0C..+0x0F. Loader copies them, but no timeline reader consumes them. Closed opcode and callee chains pass only named arguments or bounded subrecords to later tasks; skipped bytes never reach runtime fields or external APIs. | `4`; bytes per record. Byte values: `0`. |

#### 0x43: Fade texture U offset on peer

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `targetOffset` | `float` | Target texture-coordinate offset; 1 = one texture width (U) or height (V). | -4 to 8 UV units; 71 distinct values. |
| 0x0C | `stored0C` | `uint8_t[]` | Retained bytes at +0x0C..+0x0F. Loader copies them, but no timeline reader consumes them. Closed opcode and callee chains pass only named arguments or bounded subrecords to later tasks; skipped bytes never reach runtime fields or external APIs. | `4`; bytes per record. Byte values: `0`. |

#### 0x44: Fade texture V offset

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `targetOffset` | `float` | Target texture-coordinate offset; 1 = one texture width (U) or height (V). | 20 distinct stored values, rounded: `-0.699999`, `-0.4`, `-0.3`, `-0.299999`, `0`, `0.0999997`, `0.18`, `0.2`, `0.28`, `0.3`, `0.4`, `0.44`, `0.46`, `0.499999`, `0.5`, `0.6`, `0.7`, `0.999999`, `1.3`; UV units. |
| 0x0C | `stored0C` | `uint8_t[]` | Retained bytes at +0x0C..+0x0F. Loader copies them, but no timeline reader consumes them. Closed opcode and callee chains pass only named arguments or bounded subrecords to later tasks; skipped bytes never reach runtime fields or external APIs. | `4`; bytes per record. Byte values: `0`. |

#### 0x45: Fade texture V offset on peer

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `targetOffset` | `float` | Target texture-coordinate offset; 1 = one texture width (U) or height (V). | 39 distinct stored values, rounded: `-1`, `-0.8`, `-0.6`, `0`, `0.3`, `0.37`, `0.4`, `0.439999`, `0.48`, `0.5`, `0.55`, `0.6`, `0.7`, `0.709999`, `0.8`, `0.9`, `0.929999`, `0.999999`, `1`, `1.01`, `1.03`, `1.07`, `1.15`, `1.2`, `1.39`, `1.59`, `1.9`, `2`, `2.6`; UV units. |
| 0x0C | `stored0C` | `uint8_t[]` | Retained bytes at +0x0C..+0x0F. Loader copies them, but no timeline reader consumes them. Closed opcode and callee chains pass only named arguments or bounded subrecords to later tasks; skipped bytes never reach runtime fields or external APIs. | `4`; bytes per record. Byte values: `0`. |

#### 0x46: Fade generated element color

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `targetColor` | `uint32_t` | Actor target color in BGRA byte order | 0 to 2160679040 color; 201 distinct values; step 1. |
| 0x0C | `stored0C` | `uint8_t[]` | Retained bytes at +0x0C..+0x0F. Loader copies them, but no timeline reader consumes them. Closed opcode and callee chains pass only named arguments or bounded subrecords to later tasks; skipped bytes never reach runtime fields or external APIs. | `4`; bytes per record. Byte values: `0`. |

#### 0x47: Fade generated element color on peer

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `targetColor` | `uint32_t` | Actor target color in BGRA byte order | 0 to 2161140352 color; 124 distinct values; step 1. |
| 0x0C | `stored0C` | `uint8_t[]` | Retained bytes at +0x0C..+0x0F. Loader copies them, but no timeline reader consumes them. Closed opcode and callee chains pass only named arguments or bounded subrecords to later tasks; skipped bytes never reach runtime fields or external APIs. | `4`; bytes per record. Byte values: `0`. |

#### 0x48: Ramp generated element value

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `targetValue` | `float` | Actor distortion amount: supplies equal horizontal and vertical displacement before projection; 0 disables distortion when the ramp ends. | 12 distinct stored values, rounded: `0`, `0.0001`, `0.01`, `0.02`, `0.04`, `0.05`, `0.1`, `0.12`, `0.5`, `0.6`; displacement units before projection. |
| 0x0C | `stored0C` | `uint8_t[]` | Retained bytes at +0x0C..+0x0F. Loader copies them, but no timeline reader consumes them. Closed opcode and callee chains pass only named arguments or bounded subrecords to later tasks; skipped bytes never reach runtime fields or external APIs. | `4`; bytes per record. Byte values: `0`. |

#### 0x49: Ramp generated element value on peer

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `targetValue` | `float` | Actor distortion amount: supplies equal horizontal and vertical displacement before projection; 0 disables distortion when the ramp ends. | 7 distinct stored values, rounded: `0`, `0.0229998`, `0.025`, `0.027`, `0.03`, `0.22`; displacement units before projection. |
| 0x0C | `stored0C` | `uint8_t[]` | Retained bytes at +0x0C..+0x0F. Loader copies them, but no timeline reader consumes them. Closed opcode and callee chains pass only named arguments or bounded subrecords to later tasks; skipped bytes never reach runtime fields or external APIs. | `4`; bytes per record. Byte values: `0`. |

#### 0x4A: Play sound at second actor when controlled actor

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `resourceTag` | `uint32_t` | Four raw bytes naming a [sound](Chunk_3D.md). | `925904944` = `0007` (4). |
| 0x0C | `resourceCache` | `uint32_t` | Resolved resource handle after loading | `0`; runtime. |
| 0x10 | `soundFlags` | `uint32_t` | Sound distance controls; bit 8 uses ordinary vertical separation | Bit flags: each number is the sum of the masks of the bits that are on. See the bits below. |
| 0x14 | `farDistance` | `float` | Distance from the camera beyond which the sound is silent; 0 uses the current far default (initially 30 world units). | `0`; world units. |
| 0x18 | `nearDistance` | `float` | Camera distance at which the sound begins fading; 0 uses the current near default (initially 3 world units). | `0`; world units. |
| 0x1C | `stored1C` | `uint8_t[]` | Retained bytes at +0x1C..+0x1F. Loader copies them, but no timeline reader consumes them. Closed opcode and callee chains pass only named arguments or bounded subrecords to later tasks; skipped bytes never reach runtime fields or external APIs. | `4`; bytes per record. Byte values: `0`. |

| Bit | Mask | Meaning | Records set |
|---|---|---|---|
| 8 | `0x00000100` | Use ordinary 3D distance; clear counts vertical separation three times. | 0 |
| 0, 1, 2, 3, 4, 5, 6, 7, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31 | `0xFFFFFEFF` | These input bits are discarded by the shared sound path. Only mask 0x00000100 reaches the vertical-distance selector; no other flag bit enters the sound element. | 0 |

| Total | Bits it contains | Records |
|---|---|---|
| `0` | None | 4 |

For example, `0` = `0`: no bits are on.

Special sound names `shit` and `skaz` first try a name whose first byte is ASCII `1`, `2` or `3` for the actor's corresponding model-resource type; the original name is the fallback.

#### 0x51: Fade frame-overlay color

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `color[0]` | `uint8_t` | Target red level; 0 contributes none of this color. | `0`, `8`, `128`, `200`, `208`, `245`, `255`; 0..255. |
| 0x09 | `color[1]` | `uint8_t` | Target green level; 0 contributes none of this color. | `0`, `18`, `128`, `200`, `238`, `245`, `255`; 0..255. |
| 0x0A | `color[2]` | `uint8_t` | Target blue level; 0 contributes none of this color. | `0`, `48`, `128`, `245`, `255`; 0..255. |
| 0x0B | `color[3]` | `uint8_t` | Target alpha level; 0 is transparent. | `0`, `128`; 0..255. |

#### 0x52: Fork timeline inside recurring game-clock window

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `startTicks` | `int32_t` | Start of active game-clock window | `0`, `216000`, `234000`, `597600`, `615600`, `648000`, `1080000`, `1188000`, `1224000`, `1296000`, `1299600`, `1332000`, `1404000`, `1508400`, `1512000`, `1677600`, `1713600`, `1728000`, `1764000`, `1944000`, `2052000`, `2160000`, `2163600`, `2376000`, `2484000`, `2592000`, `2700000`, `2714400`, `2808000`, `2811600`, `2916000`, `3024000`, `3078000`, `3240000`, `3268800`, `3348000`, `3384000`, `3456000`, `3459600`, `3564000`, `3672000`, `3780000`, `3816000`, `3852000`, `3888000`, `3891600`, `3924000`, `4053600`, `4100400`, `4104000`, `4212000`, `4536000`, `4752000`, `4856400`, `4860000`; ticks. |
| 0x0C | `endTicks` | `int32_t` | End of active window | 3600 to 5162400 ticks; 141 distinct values; step 3600. |
| 0x10 | `periodTicks` | `int32_t` | Repeat period | `3600`, `7200`, `14400`, `18000`, `21600`, `39600`, `43200`, `46800`, `54000`, `57600`, `68400`, `72000`, `90000`, `93600`, `97200`, `100800`, `108000`, `115200`, `122400`, `129600`, `144000`, `158400`, `165600`, `169200`, `172800`, `180000`, `194400`, `198000`, `201600`, `208800`, `216000`, `230400`, `237600`, `360000`, `363600`, `399600`, `432000`, `489600`, `5180400`; ticks. |
| 0x14 | `windowTicks` | `int32_t` | Fork interval window | `3600`, `7200`, `10800`, `14400`, `18000`, `21600`, `36000`; ticks. |

#### 0x53: Find nearest battle target

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `resourceTag` | `uint32_t` | Sound tag, played at the nearest battle target. | Decode the original 24-byte span using these fields. |
| 0x0C | `resourceCache` | `uint32_t` | Runtime sound-resource handle cache. | Runtime resolves the tag. |
| 0x10 | `soundFlags` | `uint32_t` | Bit 8 selects ordinary vertical separation. | Mask `0x00000100`; other bits do not alter this audio path. |
| 0x14 | `farDistance` | `float` | Distance beyond which sound is silent; zero uses current far default. | World units. |
| 0x18 | `nearDistance` | `float` | Distance at which sound begins fading; zero uses current near default. | World units. |
| 0x1C | `stored1C` | `uint8_t[4]` | Retained tail; audio handler and callees do not consume these bytes. | Preserve bytes. |

#### 0x54: Drive first environment-map control with packed argument

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `resourceTag` | `uint32_t` | Four raw bytes naming a [texture](Chunk_20.md). | 34 distinct values in the files. |
| 0x0C | `resourceCache` | `uint32_t` | Resolved resource handle | `0`; runtime. |
| 0x10 | `taskArgument` | `uint16_t` | Packed environment-map alpha mode; low byte becomes bits 0..7 of the actor mode, high byte becomes bits 24..31. | Two values in the files: 68 = `0x0044`, 72 = `0x0048`; high byte always 0. The client transfers both bytes unchanged to those positions. |
| 0x12 | `stored12` | `uint8_t[]` | Retained bytes at +0x12..+0x13. Loader copies them, but no timeline reader consumes them. Closed opcode and callee chains pass only named arguments or bounded subrecords to later tasks; skipped bytes never reach runtime fields or external APIs. | `2`; bytes per record. Byte values: `0`. |

**`resourceTag` values**

| Value | Meaning | Records |
|---|---|---|
| `538993003` | Environment-map texture named `ka  `. | 2 |
| `538994295` | Environment-map texture named `wf  `. | 1 |
| `538994803` | Environment-map texture named `sh  `. | 1 |
| `538994807` | Environment-map texture named `wh  `. | 2 |
| `538995310` | Environment-map texture named `nj  `. | 1 |
| `538995553` | Environment-map texture named `ak  `. | 1 |
| `538995554` | Environment-map texture named `bk  `. | 1 |
| `538995827` | Environment-map texture named `sl  `. | 1 |
| `538996075` | Environment-map texture named `km  `. | 8 |
| `538996341` | Environment-map texture named `un  `. | 5 |
| `538996851` | Environment-map texture named `sp  `. | 1 |
| `538997877` | Environment-map texture named `ut  `. | 1 |
| `538998389` | Environment-map texture named `uv  `. | 3 |
| `540112225` | Environment-map texture named `au1 `. | 2 |
| `543518325` | Environment-map texture named `une `. | 1 |
| `812213613` | Environment-map texture named `mei0`. | 2 |
| `812934522` | Environment-map texture named `zet0`. | 2 |
| `828465773` | Environment-map texture named `mba1`. | 1 |
| `828471661` | Environment-map texture named `mya1`. | 1 |
| `828864117` | Environment-map texture named `uvg1`. | 1 |
| `829584737` | Environment-map texture named `aur1`. | 9 |
| `845247087` | Environment-map texture named `ora2`. | 1 |
| `846883181` | Environment-map texture named `miz2`. | 5 |
| `862872936` | Environment-map texture named `hen3`. | 1 |
| `863267176` | Environment-map texture named `hit3`. | 23 |
| `913470817` | Environment-map texture named `aur6`. | 4 |
| `1634891105` | Environment-map texture named `aura`. | 4 |
| `1635018082` | Environment-map texture named `beta`. | 2 |
| `1768776046` | Environment-map texture named `nami`. | 4 |
| `1852665443` | Environment-map texture named `cnmn`. | 2 |
| `1936878958` | Environment-map texture named `nmrs`. | 2 |
| `1969318510` | Environment-map texture named `njau`. | 2 |
| `1970889076` | Environment-map texture named `tayu`. | 1 |
| `2036427879` | Environment-map texture named `glay`. | 3 |

**`taskArgument` values**

| Value | Meaning | Records |
|---|---|---|
| `68` | Going by the values, 68 selects ordinary alpha blending: source * source alpha + destination * (1 - source alpha). Actor storage is proved; current environment-map draw consumption remains unproved. | 57 |
| `72` | Going by the values, 72 selects additive blending: source * source alpha + destination. Actor storage is proved; current environment-map draw consumption remains unproved. | 44 |

#### 0x55: Drive second environment-map control with packed argument

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `resourceTag` | `uint32_t` | Four raw bytes naming a [texture](Chunk_20.md). | 21 distinct values in the files. |
| 0x0C | `resourceCache` | `uint32_t` | Resolved resource handle | `0`; runtime. |
| 0x10 | `taskArgument` | `uint16_t` | Packed environment-map alpha mode; low byte becomes bits 0..7 of the actor mode, high byte becomes bits 24..31. | Two values in the files: 68 = `0x0044`, 72 = `0x0048`; high byte always 0. The client transfers both bytes unchanged to those positions. |
| 0x12 | `stored12` | `uint8_t[]` | Retained bytes at +0x12..+0x13. Loader copies them, but no timeline reader consumes them. Closed opcode and callee chains pass only named arguments or bounded subrecords to later tasks; skipped bytes never reach runtime fields or external APIs. | `2`; bytes per record. Byte values: `0`. |

**`resourceTag` values**

| Value | Meaning | Records |
|---|---|---|
| `538995310` | Environment-map texture named `nj  `. | 2 |
| `538995570` | Environment-map texture named `rk  `. | 2 |
| `538995571` | Environment-map texture named `sk  `. | 6 |
| `538996843` | Environment-map texture named `kp  `. | 1 |
| `538997611` | Environment-map texture named `ks  `. | 1 |
| `538997875` | Environment-map texture named `st  `. | 2 |
| `538997879` | Environment-map texture named `wt  `. | 3 |
| `538998389` | Environment-map texture named `uv  `. | 1 |
| `543515497` | Environment-map texture named `ice `. | 3 |
| `825324900` | Environment-map texture named `du11`. | 10 |
| `828600178` | Environment-map texture named `roc1`. | 1 |
| `829584737` | Environment-map texture named `aur1`. | 1 |
| `845505385` | Environment-map texture named `ice2`. | 1 |
| `879916147` | Environment-map texture named `str4`. | 14 |
| `959985200` | Environment-map texture named `0689`. | 7 |
| `1633646199` | Environment-map texture named `wv_a`. | 3 |
| `1634891105` | Environment-map texture named `aura`. | 2 |
| `1635018082` | Environment-map texture named `beta`. | 9 |
| `1768776046` | Environment-map texture named `nami`. | 2 |
| `1801678706` | Environment-map texture named `rock`. | 1 |
| `1919908206` | Environment-map texture named `nyor`. | 2 |

**`taskArgument` values**

| Value | Meaning | Records |
|---|---|---|
| `68` | Going by the values, 68 selects ordinary alpha blending: source * source alpha + destination * (1 - source alpha). Actor storage is proved; current environment-map draw consumption remains unproved. | 67 |
| `72` | Going by the values, 72 selects additive blending: source * source alpha + destination. Actor storage is proved; current environment-map draw consumption remains unproved. | 7 |

#### 0x56: Run timed actions for battle targets

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `stored08` | `uint8_t[]` | Retained bytes at +0x08..+0x0B. Loader copies them, but no timeline reader consumes them. Closed opcode and callee chains pass only named arguments or bounded subrecords to later tasks; skipped bytes never reach runtime fields or external APIs. | `4`; bytes per record. Byte values: `0`, `66`, `111`, `252`, `255`. |

#### 0x57: Start actor timeline

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `resourceTag` | `uint32_t` | Four raw bytes naming a [timeline](Chunk_07.md). | 808464432 to 2053204851 as a four-byte identifier; 550 distinct values; step 1. |
| 0x0C | `resourceCache` | `uint32_t` | Resolved resource handle after loading | `0`; runtime. |

Resource-name examples in the files: `sdam` (`1835099251`), `vdam` (`1835099254`).

#### 0x5A: Start defensive motion

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `speed` | `float` | Playback multiplier; 1 = normal speed. | `1`; multiplier. |
| 0x0C | `loopCount` | `int16_t` | Playback count; 1 plays once, 0 repeats indefinitely. The queue stores the low byte as signed; negative counts stop advancement. | `4`; count. |
| 0x0E | `parry` | `uint16_t` | Zero selects guard, nonzero selects parry | The client accepts 0 = off and any nonzero value = on; meanings and counts follow. |
| 0x10 | `blendIn` | `float` | Frames to blend into the motion; 0 uses 1 frame. | `1`; frames. |
| 0x14 | `fadeOut` | `float` | Frames to blend back to idle; negative values use 1 frame. | `16`; frames. |
| 0x18 | `stored18` | `uint8_t[]` | Retained bytes at +0x18..+0x1B. Loader copies them, but no timeline reader consumes them. Closed opcode and callee chains pass only named arguments or bounded subrecords to later tasks; skipped bytes never reach runtime fields or external APIs. | `4`; bytes per record. Byte values: `0`. |

**`parry` values**

| Value | Meaning | Records |
|---|---|---|
| `0` | Play guard motion. | 211 |
| `1` | Play parry motion. | 129 |
| `Other nonzero values` | Play parry motion. | 0 |

#### 0x5B: Start defensive motion on peer

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `speed` | `float` | Playback multiplier; 1 = normal speed. | `1`; multiplier. |
| 0x0C | `loopCount` | `int16_t` | Playback count; 1 plays once, 0 repeats indefinitely. The queue stores the low byte as signed; negative counts stop advancement. | `2`; count. |
| 0x0E | `parry` | `uint16_t` | Zero selects guard, nonzero selects parry | The client accepts 0 = off and any nonzero value = on; meanings and counts follow. |
| 0x10 | `blendIn` | `float` | Frames to blend into the motion; 0 uses 1 frame. | `1`; frames. |
| 0x14 | `fadeOut` | `float` | Frames to blend back to idle; negative values use 1 frame. | `24`, `26`; frames. |
| 0x18 | `stored18` | `uint8_t[]` | Retained bytes at +0x18..+0x1B. Loader copies them, but no timeline reader consumes them. Closed opcode and callee chains pass only named arguments or bounded subrecords to later tasks; skipped bytes never reach runtime fields or external APIs. | `4`; bytes per record. Byte values: `0`. |

**`parry` values**

| Value | Meaning | Records |
|---|---|---|
| `0` | Play guard motion. | 2 |
| `1` | Play parry motion. | 0 |
| `Other nonzero values` | Play parry motion. | 0 |

#### 0x5C: Start movement timeline

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `stored08` | `uint8_t[]` | Retained bytes at +0x08..+0x0B. Loader copies them, but no timeline reader consumes them. Closed opcode and callee chains pass only named arguments or bounded subrecords to later tasks; skipped bytes never reach runtime fields or external APIs. | `4`; bytes per record. Byte values: `0`. |

#### 0x5E: Apply actor blowback

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `explicitParameters` | `uint16_t` | Use explicit values instead of battle preset | The client accepts 0 = off and any nonzero value = on; meanings and counts follow. |
| 0x0A | `reverse` | `int16_t` | Reverse knockback direction and exchange the front/back reaction motions when nonzero. | 0 = ordinary direction; any nonzero signed halfword = reverse. Counts follow. |
| 0x0C | `power` | `float` | Blowback power, divided by 60 during setup | `5`, `8`, `12`, `20`; world units. |
| 0x10 | `damping` | `float` | Blowback damping | 2 distinct stored values, rounded: `0.125`; multiplier. |
| 0x14 | `motionDuration` | `float` | Motion and blowback duration | `0`, `25`; frames. |

**`explicitParameters` values**

| Value | Meaning | Records |
|---|---|---|
| `0` | Use the battle blowback preset (preset 1 without battle status). | 404 |
| `1` | Use power, damping and motionDuration from this command. | 6 |
| `Other nonzero values` | Use power, damping and motionDuration from this command. | 0 |

**`reverse` values**

| Value | Meaning | Records |
|---|---|---|
| `0` | Ordinary knockback direction. | 401 |
| `1` | Reverse knockback direction. | 9 |
| `Other nonzero signed halfwords` | Reverse knockback direction. | 0 |

#### 0x5F: Kill all tasks belonging to child timeline

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `resourceTag` | `uint32_t` | Four raw bytes naming a [timeline](Chunk_07.md). | 808464492 to 2054517603 as a four-byte identifier; 956 distinct values; step 1. |
| 0x0C | `resourceCache` | `uint32_t` | Resolved resource handle after loading | `0`; runtime. |

Resource-name examples in the files: `fsh1` (`828928870`), `fsh0` (`812151654`).

#### 0x60: Play direct sound and retain playback handle

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `resourceTag` | `uint32_t` | Four raw bytes naming a [sound](Chunk_3D.md). | 808464689 to 960049720 as a four-byte identifier; 999 distinct values; step 1. |
| 0x0C | `resourceCache` | `uint32_t` | Resolved resource handle after loading | `0`; runtime. |
| 0x10 | `stored10` | `uint8_t[]` | Retained bytes at +0x10..+0x1F. Loader copies them, but no timeline reader consumes them. Closed opcode and callee chains pass only named arguments or bounded subrecords to later tasks; skipped bytes never reach runtime fields or external APIs. | `16`; bytes per record. Byte values: `0`. |

Resource-name examples in the files: `6121` (`825372982`), `1005` (`892350513`).

#### 0x62: Turn first actor toward second in steps

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `turnStep` | `float` | Turn step converted to radians | `45`; degrees. |

#### 0x6B: Evaluate expression

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `expressionType` | `int16_t` | Expression operator | 5 distinct values in the files. |
| 0x0A | `literalKind` | `int16_t` | Tagged literal selector for operation 28 | `0` (11,556), `1` (11,556), `3` (11,557); enum. |
| 0x0C | `literal` | `int32_t / float` | Optional payload for operation 28: signed integer, float, or signed operand selector. | Kinds 1, 2, and 3 read four bytes at +0x0C; other kinds reuse the previous result. |

| Value | Meaning | Records |
|---|---|---|
| 5 | Multiply. | 0 |
| 6 | Divide. | 0 |
| 7 | Add. | 0 |
| 8 | Subtract. | 0 |
| 9 | Shift left by right operand masked to 31. | 0 |
| 10 | Signed shift right by right operand masked to 31. | 0 |
| 11 | Not equal. | 0 |
| 12 | Equal. | 11,520 |
| 13 | Greater than or equal. | 0 |
| 14 | Less than or equal. | 31 |
| 15 | Greater than. | 4 |
| 16 | Less than. | 0 |
| 17 | Bitwise AND. | 1 |
| 18 | Bitwise OR. | 0 |
| 20 | Assign expression slot. | 0 |
| 21 | Add and assign expression slot. | 0 |
| 22 | Subtract and assign expression slot. | 0 |
| 23 | Multiply and assign expression slot. | 0 |
| 24 | Divide and assign expression slot. | 0 |
| 28 | Push tagged literal or queried operand. | 23,113 |
| 29 | Clear stack and push current result. | 0 |
| Other signed halfwords | Keep and push current right-hand result. | 0 |

For operation 28, literal kind 1 reads a signed integer at +0x0C; kind 2 reads a float there.
The expression prefix is 12 bytes; the usual pushed literal extends it to 16 bytes.
In 38 installed push records, the encoded length is 12 and the literal overlaps the next control word: `875` (`0x0000036B`).
Preserve this overlap when editing those records.
Kind 3 queries the operand selector there. Other kinds push the previous expression result.
For other operations, literalKind and literal bytes do not supply the operands; the value stack does.

Pushed signed integer values in the files: `0`, `1`, `2`, `3`, `4`, `5`, `6`, `7`, `8`, `9`, `10`, `11`, `12`, `13`, `14`, `15`, `16`, `17`, `18`, `19`, `20`, `21`, `22`, `23`, `63`, `256`, `257`, `258`, `259`, `260`, `261`, `262`, `263`, `875`.
No floating-point literals occur; the client accepts kind 2.

| Literal kind | Meaning | Records |
|---|---|---|
| 1 | Signed integer | 11,556 |
| 2 | Binary32 float | 0 |
| 3 | Queried operand | 11,557 |
| 0 | For operator 28, push the previous expression result; ignored by other operators. | 11,556 |
| Other signed halfwords | For operator 28, push the previous expression result. | 0 |

| Operand selector | Meaning | Records |
|---|---|---|
| 17 | Read expression slot 0. | 0 |
| 18 | Read expression slot 1. | 0 |
| 19 | Read expression slot 2. | 0 |
| 20 | Read expression slot 3. | 0 |
| 21 | Read expression slot 4. | 0 |
| 22 | Read expression slot 5. | 0 |
| 23 | Read expression slot 6. | 0 |
| 24 | Read expression slot 7. | 0 |
| 25 | Read expression slot 8. | 0 |
| 26 | Read expression slot 9. | 0 |
| 27 | Read expression slot 10. | 0 |
| 28 | Read expression slot 11. | 0 |
| 29 | Read expression slot 12. | 0 |
| 30 | Read expression slot 13. | 0 |
| 31 | Read expression slot 14. | 0 |
| 32 | Read expression slot 15. | 0 |
| 4 | Random integer from -5 through 4. | 0 |
| 33 | Action command number. | 0 |
| 34 | Action command argument. | 0 |
| 35 | Action info. | 0 |
| 36 | Action expression parameter. | 0 |
| 37 | Packed result and target counts. | 0 |
| 39 | Result count. | 0 |
| 40 | Reaction. | 222 |
| 41 | Special effect. | 0 |
| 42 | Animation. | 0 |
| 43 | Result control flags. | 7,492 |
| 44 | Motion and blowback selectors. | 0 |
| 45 | Result parameter. | 465 |
| 46 | Message. | 0 |
| 47 | Additional effect. | 27 |
| 48 | Additional-effect animation. | 0 |
| 49 | Additional-effect parameter. | 0 |
| 50 | Additional-effect message. | 0 |
| 51 | Spikes effect. | 72 |
| 52 | Spikes animation. | 0 |
| 53 | Spikes parameter. | 0 |
| 54 | Spikes message. | 0 |
| 56 | Caster is a player entity. | 1 |
| 57 | First actor belongs to entity category 0x01000000. | 0 |
| 58 | First actor model resource type, low two bits. | 2,285 |
| 59 | First actor sub-weapon event variant active. | 16 |
| 60 | Previous model resource type; preserve 8, otherwise low two bits. | 886 |
| 61 | First actor is an eligible pet or charmed non-player entity. | 2 |
| 62 | First actor is a trust entity. | 70 |
| All other selectors | Integer zero. | 19 (selector 875) |

Selectors 58..62 can use actor state directly. Other selectors require battle status; absent status gives zero.

#### 0x6E: Set actor movement scale

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `movementScale` | `float` | Actor movement scale, divided by 60 during setup | `8`, `10`, `12`; world units. |

#### 0x6F: Fade generated point-light power ratio

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `resourceTag` | `uint32_t` | Four raw bytes naming a [light generator](Chunk_05.md). | 3223657 to 1970298736 as a four-byte identifier; 198 distinct values; step 1. |
| 0x0C | `resourceCache` | `uint32_t` | Resolved generator handle | `0`; runtime. |
| 0x10 | `targetValue` | `float` | Target brightness multiplier for the generated light; 0 = zero, 1 = unchanged. | 8 distinct stored values, rounded: `0`, `5.96046e-08`, `0.5`, `0.7`, `1`; multiplier. |

Resource-name examples in the files: `zz01` (`825260666`), `lt1a` (`1630631020`).

#### 0x70: Fade generated point-light range ratio

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `resourceTag` | `uint32_t` | Four raw bytes naming a [light generator](Chunk_05.md). | 3241318 to 1970298736 as a four-byte identifier; 161 distinct values; step 1. |
| 0x0C | `resourceCache` | `uint32_t` | Resolved generator handle | `0`; runtime. |
| 0x10 | `targetValue` | `float` | Target range multiplier for the generated light; 0 = zero, 1 = unchanged. | 6 distinct stored values, rounded: `0`, `0.7`, `1`; multiplier. |

Resource-name examples in the files: `zz01` (`825260666`), `lt1a` (`1630631020`).

#### 0x71: Dispatch battle message

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `messageMode` | `uint32_t` | 0 selects primary-result message; 1 selects additional-effect message; 2 selects spikes message. Modes outside 0..2 return before message-resource lookup, actor-task creation and battle-log emission. | The client accepts the values below; counts are in the files. |

**`messageMode` values**

| Value | Meaning | Records |
|---|---|---|
| `0` | Show the primary battle-result message. | 0 |
| `1` | Show the additional-effect message. | 72 |
| `2` | Show the spikes-effect message. | 11 |
| `Other values` | Modes outside 0..2 return before message-resource lookup, actor-task creation and battle-log emission. | 0 |

#### 0x72: Fade screen-wash color

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `color[0]` | `uint8_t` | Target red level; 0 contributes none of this color. | `0`, `2`, `5`, `6`, `8`, `10`, `12`, `16`, `17`, `18`, `20`, `24`, `26`, `28`, `30`, `32`, `33`, `35`, `38`, `40`, `41`, `48`, `50`, `58`, `60`, `63`, `64`, `66`, `67`, `68`, `70`, `73`, `78`, `88`, `90`, `95`, `96`, `98`, `100`, `107`, `108`, `110`, `118`, `128`, `137`, `140`, `148`, `155`, `168`, `175`, `180`, `188`, `195`, `196`, `205`, `250`, `255`; 0..255. |
| 0x09 | `color[1]` | `uint8_t` | Target green level; 0 contributes none of this color. | `0`, `2`, `3`, `4`, `5`, `7`, `8`, `10`, `14`, `15`, `16`, `17`, `18`, `20`, `22`, `24`, `25`, `26`, `28`, `30`, `32`, `36`, `38`, `40`, `48`, `50`, `52`, `58`, `60`, `64`, `67`, `68`, `70`, `72`, `73`, `78`, `80`, `88`, `90`, `95`, `96`, `98`, `100`, `107`, `108`, `110`, `116`, `118`, `120`, `128`, `138`, `140`, `148`, `180`, `188`, `195`, `196`, `205`, `215`, `220`, `250`, `255`; 0..255. |
| 0x0A | `color[2]` | `uint8_t` | Target blue level; 0 contributes none of this color. | `0`, `1`, `2`, `3`, `8`, `10`, `12`, `13`, `15`, `16`, `18`, `20`, `22`, `24`, `28`, `30`, `32`, `36`, `37`, `38`, `40`, `44`, `48`, `50`, `58`, `60`, `64`, `67`, `68`, `70`, `78`, `80`, `88`, `90`, `96`, `98`, `108`, `118`, `120`, `123`, `128`, `139`, `140`, `148`, `160`, `168`, `180`, `188`, `195`, `196`, `205`, `220`, `250`, `255`; 0..255. |
| 0x0B | `color[3]` | `uint8_t` | Target alpha level; 0 is transparent. | `0`, `10`, `12`, `18`, `20`, `30`, `35`, `40`, `44`, `48`, `60`, `78`, `88`, `90`, `100`, `128`; 0..255. |

#### 0x73: Execute child timeline

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `resourceTag` | `uint32_t` | Four raw bytes naming a [timeline](Chunk_07.md). | 808464499 to 2038001772 as a four-byte identifier; 369 distinct values; step 1. |
| 0x0C | `resourceCache` | `uint32_t` | Resolved resource handle after loading | `0`; runtime. |
| 0x10 | `stored10` | `uint8_t[]` | Retained bytes at +0x10..+0x13. Loader copies them, but no timeline reader consumes them. Closed opcode and callee chains pass only named arguments or bounded subrecords to later tasks; skipped bytes never reach runtime fields or external APIs. | `4`; bytes per record. Byte values: `0`. |

Resource-name examples in the files: `lop0` (`812674924`), `lop1` (`829452140`).

#### 0x74: No effect

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `stored08` | `uint8_t[]` | Retained bytes at +0x08..+0x13. Loader copies them, but no timeline reader consumes them. Closed opcode and callee chains pass only named arguments or bounded subrecords to later tasks; skipped bytes never reach runtime fields or external APIs. | `12`; bytes per record. Byte values: `0`, `48`, `49`, `103`, `109`, `116`. |

#### 0x75: Refresh weapon resource or slot state

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `updateMode` | `uint32_t` | Choose whether to refresh the weapon resource or enable its model node. | The client accepts 0 = refresh weapon resource; any nonzero value = enable weapon model node. Counts follow. |
| 0x0C | `weaponSlot` | `int16_t` | Index of a weapon model node tagged wep0..wep9; 0 and 1 also control the primary and secondary weapon actions. | The client forms `wep` plus the ASCII digit for the slot. Values and counts follow. |
| 0x0E | `requireStateOne` | `uint16_t` | Require actor motion state 1 when nonzero | `0` (2,291), `1` (977); boolean. |

**`weaponSlot` values**

| Value | Meaning | Records |
|---|---|---|
| `0` | Weapon model node `wep0`; primary weapon action. | 961 |
| `1` | Weapon model node `wep1`; secondary weapon action. | 590 |
| `2` | Weapon model node `wep2`. | 1,554 |
| `3` | Weapon model node `wep3`. | 79 |
| `4` | Weapon model node `wep4`. | 64 |
| `5` | Weapon model node `wep5`. | 11 |
| `6` | Weapon model node `wep6`. | 3 |
| `7` | Weapon model node `wep7`. | 6 |
| `8` | Weapon model node `wep8`. | 0 |
| `9` | Weapon model node `wep9`. | 0 |

**`updateMode` values**

| Value | Meaning | Records |
|---|---|---|
| `0` | Refresh weapon resource and its visibility state. | 901 |
| `1` | Enable weapon model node. | 2,367 |
| `Other nonzero values` | Same as 1. | 0 |

**`requireStateOne` values**

| Value | Meaning | Records |
|---|---|---|
| `0` | Apply in any actor motion state. | 2,291 |
| `1` | Apply only when actor motion state is 1 (battle stance). | 977 |
| `Other nonzero values` | Same as 1. | 0 |

#### 0x76: Start selected weapon-kind timeline

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `weaponKind` | `uint32_t` | Choose how the actor's ranged-weapon kind selects a timeline. | The client accepts the values below; other values act as 0. |

**`weaponKind` values**

| Value | Meaning | Records |
|---|---|---|
| `0` | Use the actor's nonnegative weapon kind unchanged in `lcNN`. | 31 |
| `1` | Use kind 0, 1 or 2; kinds above 2 use 0 in `lcNN`. | 49 |
| `2` | Use kind 11 when equipped; all other kinds use 10 in `lcNN`. | 8 |
| `Other values` | Same as 0. | 0 |

Kinds come from `rangedWeaponKind` in the actor's [appearance attributes](Chunk_45.md).

#### 0x77: Start selected peer weapon-kind timeline

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `weaponKind` | `uint32_t` | Choose how the actor's ranged-weapon kind selects a timeline. | The client accepts the values below; other values act as 0. |

**`weaponKind` values**

| Value | Meaning | Records |
|---|---|---|
| `0` | Use the actor's nonnegative weapon kind unchanged in `lsNN`. | 54 |
| `1` | Use kind 0, 1 or 2; kinds above 2 use 0 in `lsNN`. | 49 |
| `2` | Use kind 11 when equipped; all other kinds use 10 in `lsNN`. | 8 |
| `Other values` | Same as 0. | 0 |

Kinds come from `rangedWeaponKind` in the actor's [appearance attributes](Chunk_45.md).

#### 0x78: Play footstep sound

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `farDistance` | `float` | Distance from the camera beyond which the footstep is silent; 0 uses the current far default (initially 30 world units). | `0`; world units. |
| 0x0C | `nearDistance` | `float` | Camera distance at which the footstep begins fading; 0 uses the current near default (initially 3 world units). | `0`; world units. |
| 0x10 | `stored10` | `uint8_t[]` | Retained bytes at +0x10..+0x13. Loader copies them, but no timeline reader consumes them. Closed opcode and callee chains pass only named arguments or bounded subrecords to later tasks; skipped bytes never reach runtime fields or external APIs. | `4`; bytes per record. Byte values: `0`. |

#### 0x79: Set battle motion tag

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `motionIndex` | `uint32_t` | Index in the battle motion-name table. | 4 distinct values in the files. |

**`motionIndex` values**

| Value | Meaning | Records |
|---|---|---|
| `0` | Select motion `btl ` (default). | 319 |
| `1` | Select motion `1tl ` (variant 1). | 235 |
| `2` | Select motion `2tl ` (variant 2). | 70 |
| `3` | Select motion `3tl ` (variant 3). | 46 |

#### 0x7A: Bind actor with position offset and attachment point

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x10 | `attachmentOffset[0]` | `float` | Attachment position offset | `0`, `0.2`, `0.3`, `0.5`, `1`, `1.2`, `2`; world units. |
| 0x14 | `attachmentOffset[1]` | `float` | Attachment position offset | `-1`, `-0.6`, `0`, `0.1`, `1.2`; world units. |
| 0x18 | `attachmentOffset[2]` | `float` | Attachment position offset | `0`; world units. |
| 0x1C | `attachmentOffset[3]` | `float` | Fourth vector component, copied into the actor; position calculation uses X, Y and Z only. | `1`; homogeneous vector component, not a distance. |
| 0x20 | `attachmentPoint` | `int32_t` | Point on the second actor to which the first actor is bound for duration; offset is rotated by the second actor's yaw. | Direct [ModelPoint](Chunk_29.md) index except for -1 and 48..60 below. ModelPoint indexes run 0..127. |
| 0x08 | `stored08` | `uint8_t[]` | Retained bytes at +0x08..+0x0F. Loader copies them, but no timeline reader consumes them. Closed opcode and callee chains pass only named arguments or bounded subrecords to later tasks; skipped bytes never reach runtime fields or external APIs. | `8`; bytes per record. Byte values: `0`. |
| 0x24 | `stored24` | `uint8_t[]` | Retained bytes at +0x24..+0x2F. Loader copies them, but no timeline reader consumes them. Closed opcode and callee chains pass only named arguments or bounded subrecords to later tasks; skipped bytes never reach runtime fields or external APIs. | `12`; bytes per record. Byte values: `0`. |

**`attachmentPoint` values**

| Value | Meaning | Records |
|---|---|---|
| `0` | Use linked actor ModelPoint[0]; face opposite the linked actor. | 11 |
| `1` | Use linked actor ModelPoint[1]; face opposite the linked actor. | 1 |
| `2` | Use linked actor ModelPoint[2]; face opposite the linked actor. | 1 |
| `5` | Use linked actor ModelPoint[5]; face opposite the linked actor. | 1 |
| `6` | Use linked actor ModelPoint[6]; face opposite the linked actor. | 1 |
| `7` | Use linked actor ModelPoint[7]; face opposite the linked actor. | 1 |
| `-1` | Disable the binding. | 0 |
| `48` | Use the terrain intersection beneath the linked actor; keep its Y position. | 0 |
| `49` | Choose the linked actor's closest point among 13..20 to the actor being moved; keep the linked actor's Y. | 212 |
| `50` | Same closest-point search as 49. | 0 |
| `51` | Choose the linked actor's closest point among 13..20 to the camera; keep the linked actor's Y. | 0 |
| `52` | Use the linked actor's stored footstep-effect position; keep its current Y. | 0 |
| `53` | Use the linked actor's stored current position; keep its current Y. | 0 |
| `54` | Use linked actor ModelPoint[126]; keep its current Y. | 0 |
| `55` | Use linked actor ModelPoint[127]; keep its current Y. | 0 |
| `56` | Use linked actor ModelPoint[102]; keep its current Y. | 0 |
| `57` | Use linked actor ModelPoint[103]; keep its current Y. | 0 |
| `58` | Use linked actor ModelPoint[104]; keep its current Y. | 0 |
| `59` | Use linked actor ModelPoint[105]; keep its current Y. | 0 |
| `60` | Use linked actor ModelPoint[106]; keep its current Y. | 0 |

Other direct point indexes select the same numbered record in the linked actor's [skeleton point array](Chunk_29.md). Their anatomical positions depend on that skeleton.

#### 0x7B: Enter zone

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `zoneId` | `int32_t` | Zone number to load; [zone data](ZoneData.md) and [entity-name tables](EntityNames.md) use the same number. | 25 distinct values in the files. |
| 0x0C | `stored0C` | `uint8_t[]` | Retained bytes at +0x0C..+0x17. Loader copies them, but no timeline reader consumes them. Closed opcode and callee chains pass only named arguments or bounded subrecords to later tasks; skipped bytes never reach runtime fields or external APIs. | `12`; bytes per record. Byte values: `0`. |

**`zoneId` values**

| Value | Meaning | Records |
|---|---|---|
| `2` | Carpenters' Landing | 1 |
| `4` | Bibiki Bay | 1 |
| `24` | Lufaise Meadows | 1 |
| `25` | Misareaux Coast | 1 |
| `29` | Riverne - Site #B01 | 1 |
| `33` | Al'Taieu | 1 |
| `50` | Aht Urhgan Whitegate | 1 |
| `51` | Wajaom Woodlands | 1 |
| `54` | Arrapago Reef | 1 |
| `61` | Mount Zhayolm | 1 |
| `68` | Aydeewa Subterrane | 1 |
| `102` | La Theine Plateau | 1 |
| `103` | Valkurm Dunes | 1 |
| `104` | Jugner Forest | 1 |
| `106` | North Gustaberg | 1 |
| `109` | Pashhow Marshlands | 1 |
| `111` | Beaucedine Glacier | 1 |
| `121` | The Sanctuary of Zi'Tah | 1 |
| `123` | Yuhtunga Jungle | 1 |
| `126` | Qufim Island | 1 |
| `130` | Ru'Aun Gardens | 1 |
| `141` | Fort Ghelsba | 1 |
| `231` | Northern San d'Oria | 1 |
| `235` | Bastok Markets | 1 |
| `239` | Windurst Walls | 1 |

#### 0x7C: Set weather

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `weatherId` | `uint32_t` | Four-byte name of the weather resource in the [zone](ZoneData.md); these are name bytes, not sequential weather numbers. | Names and counts in the files follow. The client accepts matching weather resource names. |

**`weatherId` values**

| Value | Meaning | Records |
|---|---|---|
| `1634891105` | Going by the values, aurora (`aura`). | 2 |
| `1685023843` | Going by the values, cloudy weather (`clod`). | 10 |
| `1701734758` | Going by the values, clear weather (`fine`). | 20 |
| `1852399986` | Going by the values, rain (`rain`). | 3 |
| `1919182964` | Going by the values, thunder (`thdr`). | 3 |
| `1953720685` | Going by the values, mist (`mist`). | 7 |
| `1953723748` | Going by the values, dust (`dust`). | 1 |
| `2003791475` | Going by the values, snow (`snow`). | 3 |
| `2004447844` | Going by the values, dry weather (`dryw`). | 2 |
| `2037282163` | Going by the values, sunshine (`suny`). | 29 |

#### 0x7D: Set game clock

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `tickCount` | `int32_t` | Game-clock time of day; 216000 ticks = 01:00, 2160000 = 10:00, 3024000 = 14:00. | 0 to 5176800 ticks; 89 distinct values; step 3600. |

#### 0x7E: Set default weather resource

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `resourceTag` | `uint32_t` | Four raw bytes naming a [weather resource](ZoneData.md). | `808464432` = `0000` (1); `825241971` = `s101` (1). |
| 0x0C | `stored0C` | `uint8_t[]` | Retained bytes at +0x0C..+0x0F. Loader copies them, but no timeline reader consumes them. Closed opcode and callee chains pass only named arguments or bounded subrecords to later tasks; skipped bytes never reach runtime fields or external APIs. | `4`; bytes per record. Byte values: `0`. |

#### 0x7F: Fade multi-texture alpha

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `alpha` | `uint32_t` | Target opacity in levels of 1/128; 0 = transparent, 128 = full opacity. | `0`, `128`; integer. |

#### 0x81: Start camera transition

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `resourceTag` | `uint32_t` | Four raw bytes naming a [camera transition](Chunk_06.md). | No records in the files. |
| 0x0C | `resourceCache` | `uint32_t` | Resolved resource handle after loading | No records in the files. |
| variable | `storedBytes` | `uint8_t[]` | Retained bytes at +0x10 through encoded record end. Loader copies them, but no timeline reader consumes them. Closed opcode and callee chains pass only named arguments or bounded subrecords to later tasks; skipped bytes never reach runtime fields or external APIs. No corpus records exist for this opcode; this states decoder behavior for an overlong record, not an observed tail length. | No records in the files. |

#### 0x82: Fade focus parameters

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `farDistance` | `float` | Target far-focus distance | No records in the files. |
| 0x0C | `farNumber` | `int32_t` | Target far-focus number | No records in the files. |
| 0x10 | `nearDistance` | `float` | Target near-focus distance | No records in the files. |
| 0x14 | `nearNumber` | `uint32_t` | Target near-focus number | No records in the files. |
| variable | `storedBytes` | `uint8_t[]` | Retained bytes at +0x18 through encoded record end. Loader copies them, but no timeline reader consumes them. Closed opcode and callee chains pass only named arguments or bounded subrecords to later tasks; skipped bytes never reach runtime fields or external APIs. No corpus records exist for this opcode; this states decoder behavior for an overlong record, not an observed tail length. | No records in the files. |

#### 0x84: Start weapon in/out timeline

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `inOut` | `int16_t` | Weapon in/out selector | The client accepts the values below; counts are in the files. |
| 0x0A | `weaponSelector` | `int16_t` | Weapon slot selector | The client accepts the values below; counts are in the files. |

**`inOut` values**

| Value | Meaning | Records |
|---|---|---|
| `0` | Start weapon draw timeline (`in10` or `in20`, before the appearance suffix). | 68 |
| `1` | Start weapon sheathe timeline (`ot10` or `ot20`, before the appearance suffix). | 68 |
| `2` | Start secondary-prefix draw timeline `in20`; the appearance suffix still follows weaponSelector. | 0 |
| `3` | Start secondary-prefix sheathe timeline `ot20`; the appearance suffix still follows weaponSelector. | 0 |

**`weaponSelector` values**

| Value | Meaning | Records |
|---|---|---|
| `0` | Primary weapon: use in10/ot10 and primary weapon appearance. | 68 |
| `1` | Secondary weapon: use in20/ot20 and secondary weapon appearance. | 68 |

#### 0x85: Replace running actor timeline

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `resourceTag` | `uint32_t` | Four raw bytes naming a [timeline](Chunk_07.md). | 32 distinct values in the files. |
| 0x0C | `resourceCache` | `uint32_t` | Resolved resource handle after loading | `0`; runtime. |

**`resourceTag` values**

| Value | Meaning | Records |
|---|---|---|
| `808478067` | Replacement timeline named `se00`. | 8 |
| `808480876` | Replacement timeline named `lp00`. | 21 |
| `808546412` | Replacement timeline named `lp10`. | 21 |
| `812017253` | Replacement timeline named `eff0`. | 16 |
| `812085101` | Replacement timeline named `mog0`. | 8 |
| `812411747` | Replacement timeline named `ckl0`. | 4 |
| `812674147` | Replacement timeline named `clp0`. | 2 |
| `812674150` | Replacement timeline named `flp0`. | 42 |
| `812674167` | Replacement timeline named `wlp0`. | 3 |
| `812674924` | Replacement timeline named `lop0`. | 1,272 |
| `812802420` | Replacement timeline named `tar0`. | 8 |
| `812867939` | Replacement timeline named `cas0`. | 16 |
| `812935028` | Replacement timeline named `tgt0`. | 16 |
| `812938083` | Replacement timeline named `cst0`. | 64 |
| `829188963` | Replacement timeline named `ckl1`. | 4 |
| `829452140` | Replacement timeline named `lop1`. | 649 |
| `829715299` | Replacement timeline named `cst1`. | 40 |
| `846229356` | Replacement timeline named `lop2`. | 154 |
| `846492515` | Replacement timeline named `cst2`. | 16 |
| `863269731` | Replacement timeline named `cst3`. | 8 |
| `926036339` | Replacement timeline named `s127`. | 15 |
| `947155811` | Replacement timeline named `cst8`. | 8 |
| `963933027` | Replacement timeline named `cst9`. | 8 |
| `1633903987` | Replacement timeline named `seca`. | 24 |
| `1635018099` | Replacement timeline named `seta`. | 16 |
| `1701279097` | Replacement timeline named `yuge`. | 1 |
| `1702125923` | Replacement timeline named `cate`. | 6 |
| `1831888243` | Replacement timeline named `se0m`. | 8 |
| `1836278115` | Replacement timeline named `casm`. | 8 |
| `1886351212` | Replacement timeline named `loop`. | 109 |
| `1953718627` | Replacement timeline named `cast`. | 9 |
| `1999660403` | Replacement timeline named `se0w`. | 8 |

#### 0x87: Invoke actor magic action

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `actionIndex` | `uint32_t` | Task-resource number minus 2800; starts that resource's `main` timeline on the first actor. | All values in the files follow; no records in the files. The client adds 2800 to any value. |
| variable | `storedBytes` | `uint8_t[]` | Retained bytes at +0x0C through encoded record end. Loader copies them, but no timeline reader consumes them. Closed opcode and callee chains pass only named arguments or bounded subrecords to later tasks; skipped bytes never reach runtime fields or external APIs. No corpus records exist for this opcode; this states decoder behavior for an overlong record, not an observed tail length. | No records in the files. |

Resource numbers are [catalogue file IDs](../Catalog/README.md); for example, `600` requests resource 3400 and `921` requests resource 3721.

#### 0x88: Lock actor color for duration

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `stored08` | `uint8_t[]` | Retained bytes at +0x08..+0x0B. Loader copies them, but no timeline reader consumes them. Closed opcode and callee chains pass only named arguments or bounded subrecords to later tasks; skipped bytes never reach runtime fields or external APIs. | `4`; bytes per record. Byte values: `0`. |

#### 0x89: Lock actor look-at for duration

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `stored08` | `uint8_t[]` | Retained bytes at +0x08..+0x0B. Loader copies them, but no timeline reader consumes them. Closed opcode and callee chains pass only named arguments or bounded subrecords to later tasks; skipped bytes never reach runtime fields or external APIs. | `4`; bytes per record. Byte values: `0`. |

#### 0x8A: Play sound into indexed handle slot

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `resourceTag` | `uint32_t` | Four raw bytes naming a [sound](Chunk_3D.md). | 35 distinct values in the files. |
| 0x0C | `resourceCache` | `uint32_t` | Resolved resource handle after loading | `0`; runtime. |
| 0x20 | `soundSlot` | `int32_t` | Index in eight sound handles shared by all timeline tasks; a later stop command uses the same slot. | The client uses slots 0..7; all are listed below. |
| 0x10 | `stored10` | `uint8_t[]` | Retained bytes at +0x10..+0x1F. Loader copies them, but no timeline reader consumes them. Closed opcode and callee chains pass only named arguments or bounded subrecords to later tasks; skipped bytes never reach runtime fields or external APIs. | `16`; bytes per record. Byte values: `0`. |

**`resourceTag` values**

| Value | Meaning | Records |
|---|---|---|
| `808529974` | Motion or sound resource name | 1 |
| `808661047` | Motion or sound resource name | 1 |
| `808726582` | Motion or sound resource name | 1 |
| `808727096` | Motion or sound resource name | 1 |
| `808923448` | Motion or sound resource name | 1 |
| `825372984` | Motion or sound resource name | 1 |
| `825373496` | Motion or sound resource name | 1 |
| `825569332` | Motion or sound resource name | 7 |
| `825700914` | Motion or sound resource name | 1 |
| `842019126` | Motion or sound resource name | 1 |
| `842084406` | Motion or sound resource name | 1 |
| `842084662` | Motion or sound resource name | 3 |
| `842149940` | Motion or sound resource name | 10 |
| `842346546` | Motion or sound resource name | 1 |
| `858796344` | Motion or sound resource name | 1 |
| `858992689` | Motion or sound resource name | 1 |
| `875704631` | Motion or sound resource name | 2 |
| `875769905` | Motion or sound resource name | 1 |
| `892350512` | Motion or sound resource name | 1 |
| `892350518` | Motion or sound resource name | 1 |
| `892416053` | Motion or sound resource name | 7 |
| `909717815` | Motion or sound resource name | 1 |
| `925904950` | Motion or sound resource name | 1 |
| `925970486` | Motion or sound resource name | 1 |
| `926101814` | Motion or sound resource name | 1 |
| `926167091` | Motion or sound resource name | 1 |
| `926232630` | Motion or sound resource name | 1 |
| `942682166` | Motion or sound resource name | 1 |
| `942682422` | Motion or sound resource name | 1 |
| `942878775` | Motion or sound resource name | 4 |
| `942879029` | Motion or sound resource name | 1 |
| `943009844` | Motion or sound resource name | 1 |
| `959459382` | Motion or sound resource name | 1 |
| `959524912` | Motion or sound resource name | 1 |
| `960049206` | Motion or sound resource name | 1 |

**`soundSlot` values**

| Value | Meaning | Records |
|---|---|---|
| `0` | Play into sound-handle slot 0. | 62 |
| `1` | Play into sound-handle slot 1. | 0 |
| `2` | Play into sound-handle slot 2. | 0 |
| `3` | Play into sound-handle slot 3. | 0 |
| `4` | Play into sound-handle slot 4. | 0 |
| `5` | Play into sound-handle slot 5. | 0 |
| `6` | Play into sound-handle slot 6. | 0 |
| `7` | Play into sound-handle slot 7. | 0 |

#### 0x8B: Stop sound from indexed handle slot

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `resourceTag` | `uint32_t` | Four raw bytes naming a [sound](Chunk_3D.md). | 30 distinct values in the files. |
| 0x0C | `resourceCache` | `uint32_t` | Resolved resource handle after loading | `0`; runtime. |
| 0x20 | `soundSlot` | `int32_t` | Index in eight sound handles shared by all timeline tasks; a later stop command uses the same slot. | The client uses slots 0..7; all are listed below. |
| 0x10 | `stored10` | `uint8_t[]` | Retained bytes at +0x10..+0x1F. Loader copies them, but no timeline reader consumes them. Closed opcode and callee chains pass only named arguments or bounded subrecords to later tasks; skipped bytes never reach runtime fields or external APIs. | `16`; bytes per record. Byte values: `0`. |

**`resourceTag` values**

| Value | Meaning | Records |
|---|---|---|
| `808464689` | Motion or sound resource name | 1 |
| `808661047` | Motion or sound resource name | 1 |
| `808726582` | Motion or sound resource name | 1 |
| `808727096` | Motion or sound resource name | 1 |
| `808923448` | Motion or sound resource name | 1 |
| `825372984` | Motion or sound resource name | 1 |
| `825373496` | Motion or sound resource name | 1 |
| `825569332` | Motion or sound resource name | 7 |
| `825700914` | Motion or sound resource name | 1 |
| `842019126` | Motion or sound resource name | 1 |
| `842084662` | Motion or sound resource name | 3 |
| `842149940` | Motion or sound resource name | 3 |
| `842149942` | Motion or sound resource name | 1 |
| `842346546` | Motion or sound resource name | 1 |
| `858796344` | Motion or sound resource name | 1 |
| `858992689` | Motion or sound resource name | 1 |
| `875704631` | Motion or sound resource name | 2 |
| `875769905` | Motion or sound resource name | 1 |
| `892416053` | Motion or sound resource name | 8 |
| `909717815` | Motion or sound resource name | 1 |
| `925970486` | Motion or sound resource name | 1 |
| `926101814` | Motion or sound resource name | 1 |
| `926167091` | Motion or sound resource name | 1 |
| `926232630` | Motion or sound resource name | 1 |
| `942682422` | Motion or sound resource name | 1 |
| `942878775` | Motion or sound resource name | 4 |
| `942879029` | Motion or sound resource name | 1 |
| `943009844` | Motion or sound resource name | 1 |
| `959524912` | Motion or sound resource name | 1 |
| `960049206` | Motion or sound resource name | 1 |

**`soundSlot` values**

| Value | Meaning | Records |
|---|---|---|
| `0` | Stop playback from sound-handle slot 0. | 51 |
| `1` | Stop playback from sound-handle slot 1. | 0 |
| `2` | Stop playback from sound-handle slot 2. | 0 |
| `3` | Stop playback from sound-handle slot 3. | 0 |
| `4` | Stop playback from sound-handle slot 4. | 0 |
| `5` | Stop playback from sound-handle slot 5. | 0 |
| `6` | Stop playback from sound-handle slot 6. | 0 |
| `7` | Stop playback from sound-handle slot 7. | 0 |

#### 0x8C: Set idle motion tag

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `motionIndex` | `uint32_t` | Index in the idle motion-name table. | 4 distinct values in the files. |

**`motionIndex` values**

| Value | Meaning | Records |
|---|---|---|
| `0` | Select motion `idl ` (default). | 290 |
| `1` | Select motion `1dl ` (variant 1). | 272 |
| `2` | Select motion `2dl ` (variant 2). | 74 |
| `3` | Select motion `3dl ` (variant 3). | 48 |

#### 0x8D: Set race

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `value` | `uint32_t` | Actor race number. | Low 8 bits select the entity race; names and file counts follow. Without an entity, the full value is stored as the default race. |

**`value` values**

| Value | Meaning | Records |
|---|---|---|
| `0` | Race-model bank 0 shares race bank 1 equipment resources and skeleton resource file ID 7072. Zero is not a separately named playable race. | 0 |
| `1` | Hume male | 103 |
| `2` | Hume female | 25 |
| `3` | Elvaan male | 51 |
| `4` | Elvaan female | 18 |
| `5` | Tarutaru male | 13 |
| `6` | Tarutaru female | 7 |
| `7` | Mithra | 21 |
| `8` | Galka | 14 |
| `29` | Uses race-model resource bank 29, with skeleton resource file ID 30696 and that bank's nine-slot equipment table. This identifies the client lookup bank; no global playable-race name is assigned. | 0 |
| `30` | Uses race-model resource bank 30, with skeleton resource file ID 29912 and that bank's nine-slot equipment table. This identifies the client lookup bank; no global playable-race name is assigned. | 0 |
| `31` | Uses race-model resource bank 31, with skeleton resource file ID 30304 and that bank's nine-slot equipment table. This identifies the client lookup bank; no global playable-race name is assigned. | 0 |
| `32` | Uses race-model resource bank 32, with skeleton resource file ID 55295 and that bank's nine-slot equipment table. This identifies the client lookup bank; no global playable-race name is assigned. | 0 |
| `33` | Uses race-model resource bank 33, with skeleton resource file ID 55329 and that bank's nine-slot equipment table. This identifies the client lookup bank; no global playable-race name is assigned. | 0 |
| `34` | Uses race-model resource bank 34, with skeleton resource file ID 55363 and that bank's nine-slot equipment table. This identifies the client lookup bank; no global playable-race name is assigned. | 0 |
| `35` | Uses race-model resource bank 35, with skeleton resource file ID 55397 and that bank's nine-slot equipment table. This identifies the client lookup bank; no global playable-race name is assigned. | 0 |
| `36` | Uses race-model resource bank 36, with skeleton resource file ID 55431 and that bank's nine-slot equipment table. This identifies the client lookup bank; no global playable-race name is assigned. | 0 |
| `9..28, 37..255` | Lookup depends on actor path: positive races 9..28 and 37 or greater fall back to bank 32 in race-equipment/type-8 paths, or bank 1 in ordinary race-model loading. For actors using an attached entity race, bytes 128..255 sign-extend to negative values and bypass these positive-range checks; no valid race-bank mapping is established for that subset. | 0 |

#### 0x8E: Set face and race appearance

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `value` | `uint32_t` | Appearance model index in slot 0; the selected actor model type determines whether it is a face/hair choice or a whole-model variant. | The client stores the low 16 bits. Values and file counts follow; the visible model is specific to the actor's race and model type. |

**`value` values**

| Value | Meaning | Records |
|---|---|---|
| `0` | Unknown | 3 |
| `1` | Unknown | 7 |
| `2` | Unknown | 5 |
| `3` | Unknown | 11 |
| `4` | Unknown | 4 |
| `5` | Unknown | 8 |
| `6` | Unknown | 11 |
| `7` | Unknown | 7 |
| `8` | Unknown | 3 |
| `9` | Unknown | 1 |
| `10` | Unknown | 8 |
| `11` | Unknown | 10 |
| `12` | Unknown | 4 |
| `13` | Unknown | 3 |
| `14` | Unknown | 5 |
| `15` | Unknown | 5 |
| `25` | Unknown | 1 |
| `26` | Unknown | 1 |
| `27` | Unknown | 4 |
| `28` | Unknown | 24 |
| `29` | Unknown | 103 |
| `30` | Unknown | 24 |

#### 0x8F: Set head equipment

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `value` | `uint32_t` | Appearance model number for head, slot 1; not an inventory item ID. The low 12 bits select a model within the race's slot resource ranges. | 0 to 365 integer; 78 distinct values; step 1. |

The client stores the low 16 bits and replaces bits 12..15 with slot 1 during the race-model lookup. Model 0 selects that slot's base appearance. [Appearance attributes](Chunk_45.md) describe the loaded model's motion and attachment choices.

#### 0x90: Set body equipment

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `value` | `uint32_t` | Appearance model number for body, slot 2; not an inventory item ID. The low 12 bits select a model within the race's slot resource ranges. | 0 to 343 integer; 81 distinct values; step 1. |

The client stores the low 16 bits and replaces bits 12..15 with slot 2 during the race-model lookup. Model 0 selects that slot's base appearance. [Appearance attributes](Chunk_45.md) describe the loaded model's motion and attachment choices.

#### 0x91: Set hand equipment

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `value` | `uint32_t` | Appearance model number for hands, slot 3; not an inventory item ID. The low 12 bits select a model within the race's slot resource ranges. | 0 to 363 integer; 74 distinct values; step 1. |

The client stores the low 16 bits and replaces bits 12..15 with slot 3 during the race-model lookup. Model 0 selects that slot's base appearance. [Appearance attributes](Chunk_45.md) describe the loaded model's motion and attachment choices.

#### 0x92: Set leg equipment

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `value` | `uint32_t` | Appearance model number for legs, slot 4; not an inventory item ID. The low 12 bits select a model within the race's slot resource ranges. | 0 to 364 integer; 67 distinct values; step 1. |

The client stores the low 16 bits and replaces bits 12..15 with slot 4 during the race-model lookup. Model 0 selects that slot's base appearance. [Appearance attributes](Chunk_45.md) describe the loaded model's motion and attachment choices.

#### 0x93: Set foot equipment

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `value` | `uint32_t` | Appearance model number for feet, slot 5; not an inventory item ID. The low 12 bits select a model within the race's slot resource ranges. | 0 to 364 integer; 79 distinct values; step 1. |

The client stores the low 16 bits and replaces bits 12..15 with slot 5 during the race-model lookup. Model 0 selects that slot's base appearance. [Appearance attributes](Chunk_45.md) describe the loaded model's motion and attachment choices.

#### 0x94: Set main weapon equipment

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `value` | `uint32_t` | Appearance model number for main weapon, slot 6; not an inventory item ID. The low 12 bits select a model within the race's slot resource ranges. | 0 to 709 integer; 131 distinct values; step 1. |

The client stores the low 16 bits and replaces bits 12..15 with slot 6 during the race-model lookup. Model 0 selects that slot's base appearance. [Appearance attributes](Chunk_45.md) describe the loaded model's motion and attachment choices.

#### 0x95: Set sub weapon equipment

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `value` | `uint32_t` | Appearance model number for secondary weapon or shield, slot 7; not an inventory item ID. The low 12 bits select a model within the race's slot resource ranges. | All values in the files follow; the exact visible equipment names are unknown. |

The client stores the low 16 bits and replaces bits 12..15 with slot 7 during the race-model lookup. Model 0 selects that slot's base appearance. [Appearance attributes](Chunk_45.md) describe the loaded model's motion and attachment choices.

**`value` values**

| Value | Meaning | Records |
|---|---|---|
| `0` | Base appearance for this slot. | 159 |
| `21` | Unknown | 1 |
| `25` | Unknown | 1 |
| `26` | Unknown | 4 |
| `27` | Unknown | 1 |
| `28` | Unknown | 1 |
| `29` | Unknown | 2 |
| `30` | Unknown | 1 |
| `32` | Unknown | 1 |
| `35` | Unknown | 4 |
| `36` | Unknown | 4 |
| `38` | Unknown | 2 |
| `41` | Unknown | 2 |
| `42` | Unknown | 8 |
| `43` | Unknown | 2 |
| `45` | Unknown | 4 |
| `47` | Unknown | 2 |
| `48` | Unknown | 1 |
| `49` | Unknown | 1 |
| `53` | Unknown | 2 |
| `117` | Unknown | 3 |
| `118` | Unknown | 2 |
| `126` | Unknown | 1 |
| `127` | Unknown | 1 |
| `128` | Unknown | 1 |
| `129` | Unknown | 1 |
| `140` | Unknown | 1 |
| `180` | Unknown | 1 |
| `309` | Unknown | 1 |
| `312` | Unknown | 1 |
| `313` | Unknown | 2 |
| `314` | Unknown | 2 |
| `315` | Unknown | 1 |
| `367` | Unknown | 2 |
| `379` | Unknown | 2 |
| `394` | Unknown | 2 |
| `492` | Unknown | 1 |
| `509` | Unknown | 2 |
| `510` | Unknown | 1 |
| `613` | Unknown | 1 |
| `617` | Unknown | 1 |
| `647` | Unknown | 1 |
| `653` | Unknown | 1 |
| `709` | Unknown | 1 |

#### 0x96: Set ranged equipment

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `value` | `uint32_t` | Appearance model number for ranged weapon, slot 8; not an inventory item ID. The low 12 bits select a model within the race's slot resource ranges. | All values in the files follow; the exact visible equipment names are unknown. |

The client stores the low 16 bits and replaces bits 12..15 with slot 8 during the race-model lookup. Model 0 selects that slot's base appearance. [Appearance attributes](Chunk_45.md) describe the loaded model's motion and attachment choices.

**`value` values**

| Value | Meaning | Records |
|---|---|---|
| `0` | Base appearance for this slot. | 42 |
| `22` | Unknown | 3 |
| `27` | Unknown | 1 |
| `30` | Unknown | 4 |
| `31` | Unknown | 1 |
| `32` | Unknown | 1 |
| `38` | Unknown | 1 |
| `43` | Unknown | 1 |
| `48` | Unknown | 1 |
| `53` | Unknown | 1 |
| `55` | Unknown | 2 |
| `57` | Unknown | 1 |
| `60` | Unknown | 1 |
| `64` | Unknown | 2 |
| `67` | Unknown | 1 |
| `76` | Unknown | 1 |
| `80` | Unknown | 1 |
| `82` | Unknown | 1 |
| `83` | Unknown | 2 |
| `89` | Unknown | 1 |
| `90` | Unknown | 6 |
| `92` | Unknown | 2 |
| `113` | Unknown | 1 |
| `114` | Unknown | 1 |
| `116` | Unknown | 2 |
| `118` | Unknown | 2 |
| `119` | Unknown | 1 |

#### 0x97: Send scheduler value to actor

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `value` | `uint32_t` | Scalar forwarded to actor vtable slot 64, ReceiveSchedulerValue. Its inherited implementation returns without changing actor state; client actor classes supply no override. | No records in the files. |
| variable | `storedBytes` | `uint8_t[]` | Retained bytes at +0x0C through encoded record end. Loader copies them, but no timeline reader consumes them. Closed opcode and callee chains pass only named arguments or bounded subrecords to later tasks; skipped bytes never reach runtime fields or external APIs. No corpus records exist for this opcode; this states decoder behavior for an overlong record, not an observed tail length. | No records in the files. |

#### 0x98: Set appearance selector

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `value` | `uint32_t` | Appearance model index in slot 0; the selected actor model type determines whether it is a face/hair choice or a whole-model variant. | The client stores the low 16 bits. Values and file counts follow; the visible model is specific to the actor's race and model type. |

**`value` values**

| Value | Meaning | Records |
|---|---|---|
| `790` | Unknown | 1 |
| `1004` | Unknown | 4 |
| `1160` | Unknown | 9 |
| `1443` | Unknown | 1 |
| `1444` | Unknown | 1 |
| `1553` | Unknown | 8 |
| `1554` | Unknown | 8 |
| `1555` | Unknown | 8 |
| `1600` | Unknown | 13 |
| `1601` | Unknown | 5 |
| `1602` | Unknown | 1 |
| `1625` | Unknown | 11 |
| `1640` | Unknown | 10 |
| `1641` | Unknown | 5 |
| `1642` | Unknown | 6 |
| `1643` | Unknown | 2 |
| `1665` | Unknown | 8 |
| `1666` | Unknown | 2 |
| `1667` | Unknown | 2 |
| `1680` | Unknown | 10 |
| `1681` | Unknown | 8 |
| `1682` | Unknown | 2 |
| `1705` | Unknown | 8 |
| `1706` | Unknown | 4 |
| `1732` | Unknown | 5 |
| `1976` | Unknown | 14 |
| `1981` | Unknown | 14 |
| `1986` | Unknown | 15 |
| `1991` | Unknown | 12 |

#### 0x99: Set model scale

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `modelScale` | `float` | Actor size multiplier; 1 = original size, 1.5 = 150%. | 5 distinct stored values, rounded: `1.25`, `1.5`; multiplier. |

A negative model scale selects the actor's automatic height/render scale (0 records in the files).

#### 0x9A: Suppress generator starts

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `value` | `uint32_t` | Argument bit 0 replaces the named actor switch. The setter stores one bit and discards all higher input bits; those bits cannot affect subsequent switch readers. | Bit flags: each number is the sum of the masks of the bits that are on. See the bits below. |

| Bit | Mask | Meaning | Records set |
|---|---|---|---|
| 0 | `0x00000001` | Suppress generator starts; clear allows them. | 162 |
| 1..31 | `0xFFFFFFFE` | Input bits discarded when the setter stores only argument bit 0 into render.visibilityFlags.generatorStartSuppressed. These bits do not change the stored switch value. | 0 |

| Total | Bits it contains | Records |
|---|---|---|
| `0` | None | 266 |
| `1` | `0x00000001` | 162 |

For example, `1` = `0x00000001`: bit 0 is on.
The client copies bit 0 only: odd values enable this setting and even values clear it.

#### 0x9B: Override constraint for duration

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `constraintIndex` | `int32_t` | Choose one of the actor's two constraint-override controls. | 0 and 1 select separate controls; values 2 and above select control 0. Meanings and file counts follow. |

**`constraintIndex` values**

| Value | Meaning | Records |
|---|---|---|
| `0` | Enable primary bone pairing: anchor key 0x7F with appearance constraintId. | 48 |
| `1` | Enable secondary bone pairing: anchor key 0x7E with subConstraintId. | 0 |
| `2..2147483647` | Same as 0. | 0 |

A constraint pairs two bones while building the pose. These keys come from the actor's [appearance attributes](Chunk_45.md); opcode 0x9B clears its override when the duration expires. If both override controls are clear, the actor's ordinary constraint state applies.

#### 0x9C: Create first doll at fixed Y

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `height` | `float` | Doll actor Y position | No records in the files. |
| variable | `storedBytes` | `uint8_t[]` | Retained bytes at +0x0C through encoded record end. Loader copies them, but no timeline reader consumes them. Closed opcode and callee chains pass only named arguments or bounded subrecords to later tasks; skipped bytes never reach runtime fields or external APIs. No corpus records exist for this opcode; this states decoder behavior for an overlong record, not an observed tail length. | No records in the files. |

#### 0x9D: Create second doll at fixed Y

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `height` | `float` | Doll actor Y position | `0`; world units. |

#### 0x9E: Set screen-anchor skeleton element

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `elementIndex` | `uint8_t` | [ModelPoint](Chunk_29.md) index used for the actor's screen target arrow. | Byte index; values in the files and special values follow. |
| 0x09 | `stored09` | `uint8_t[]` | Retained bytes at +0x09..+0x0B. Loader copies them, but no timeline reader consumes them. Closed opcode and callee chains pass only named arguments or bounded subrecords to later tasks; skipped bytes never reach runtime fields or external APIs. | `3`; bytes per record. Byte values: `0`. |

**`elementIndex` values**

| Value | Meaning | Records |
|---|---|---|
| `5` | Use ModelPoint[5] for the screen target arrow. | 4 |
| `24` | Use ModelPoint[24] for the screen target arrow. | 4 |
| `28` | Use ModelPoint[28] for the screen target arrow. | 6 |
| `29` | Use ModelPoint[29] for the screen target arrow. | 5 |
| `30` | Use ModelPoint[30] for the screen target arrow. | 4 |
| `31` | Use ModelPoint[31] for the screen target arrow. | 3 |
| `32` | Use ModelPoint[32] for the screen target arrow. | 4 |
| `40` | Use ModelPoint[40] for the screen target arrow. | 3 |
| `44` | Use ModelPoint[44] for the screen target arrow. | 1 |
| `47` | Use ModelPoint[47] for the screen target arrow. | 11 |

The ordinary indexes point into the model's [128-point array](Chunk_29.md); point 2 is the default screen/name anchor. A point's exact location comes from that model.

#### 0x9F: Set name-position skeleton element

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `elementIndex` | `uint8_t` | [ModelPoint](Chunk_29.md) index used for the actor's nameplate. | Byte index; values in the files and special values follow. |
| 0x09 | `stored09` | `uint8_t[]` | Retained bytes at +0x09..+0x0B. Loader copies them, but no timeline reader consumes them. Closed opcode and callee chains pass only named arguments or bounded subrecords to later tasks; skipped bytes never reach runtime fields or external APIs. | `3`; bytes per record. Byte values: `0`. |

**`elementIndex` values**

| Value | Meaning | Records |
|---|---|---|
| `5` | Use ModelPoint[5] for the nameplate. | 4 |
| `24` | Use ModelPoint[24] for the nameplate. | 4 |
| `28` | Use ModelPoint[28] for the nameplate. | 1 |
| `29` | Use ModelPoint[29] for the nameplate. | 3 |
| `30` | Use ModelPoint[30] for the nameplate. | 2 |
| `36` | Use ModelPoint[36] for the nameplate. | 3 |
| `40` | Use ModelPoint[40] for the nameplate. | 3 |
| `44` | Use ModelPoint[44] for the nameplate. | 1 |
| `47` | Use ModelPoint[47] for the nameplate. | 11 |

The ordinary indexes point into the model's [128-point array](Chunk_29.md); point 2 is the default screen/name anchor. A point's exact location comes from that model.

#### 0xA0: Fade first actor color and apply final color

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `targetColor` | `uint32_t` | Actor target color in BGRA byte order | No records in the files. |
| variable | `storedBytes` | `uint8_t[]` | Retained bytes at +0x0C through encoded record end. Loader copies them, but no timeline reader consumes them. Closed opcode and callee chains pass only named arguments or bounded subrecords to later tasks; skipped bytes never reach runtime fields or external APIs. No corpus records exist for this opcode; this states decoder behavior for an overlong record, not an observed tail length. | No records in the files. |

#### 0xA1: Fade second actor color and apply final color

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `targetColor` | `uint32_t` | Actor target color in BGRA byte order | `2147483648`; color. |
| 0x0C | `stored0C` | `uint8_t[]` | Retained bytes at +0x0C..+0x0F. Loader copies them, but no timeline reader consumes them. Closed opcode and callee chains pass only named arguments or bounded subrecords to later tasks; skipped bytes never reach runtime fields or external APIs. | `4`; bytes per record. Byte values: `0`. |

#### 0xA3: Update weapon resource or slot state

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `updateMode` | `uint32_t` | Choose whether to refresh the weapon resource or enable its model node. | The client accepts 0 = refresh weapon resource; any nonzero value = enable weapon model node. Counts follow. |
| 0x0C | `weaponSlot` | `int16_t` | Index of a weapon model node tagged wep0..wep9; 0 and 1 also control the primary and secondary weapon actions. | The client forms `wep` plus the ASCII digit for the slot. Values and counts follow. |
| 0x0E | `requireStateOne` | `uint16_t` | Shared weapon-update record field. Opcode 0x75 uses it to require motion state 1; opcode 0xA3 reads only updateMode and weaponSlot, then calls the update with force argument 1. | `0` (1,691); no effect. |

**`weaponSlot` values**

| Value | Meaning | Records |
|---|---|---|
| `0` | Weapon model node `wep0`; primary weapon action. | 109 |
| `1` | Weapon model node `wep1`; secondary weapon action. | 25 |
| `2` | Weapon model node `wep2`. | 8 |
| `3` | Weapon model node `wep3`. | 739 |
| `4` | Weapon model node `wep4`. | 362 |
| `5` | Weapon model node `wep5`. | 250 |
| `6` | Weapon model node `wep6`. | 157 |
| `7` | Weapon model node `wep7`. | 39 |
| `8` | Weapon model node `wep8`. | 2 |
| `9` | Weapon model node `wep9`. | 0 |

**`updateMode` values**

| Value | Meaning | Records |
|---|---|---|
| `0` | Refresh weapon resource and its visibility state. | 744 |
| `1` | Enable weapon model node. | 947 |
| `Other nonzero values` | Same as 1. | 0 |

#### 0xA4: Set run motion tag

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `motionIndex` | `uint32_t` | Index in the run motion-name table. | 4 distinct values in the files. |

**`motionIndex` values**

| Value | Meaning | Records |
|---|---|---|
| `0` | Select motion `run ` (default). | 249 |
| `1` | Select motion `1un ` (variant 1). | 174 |
| `2` | Select motion `2un ` (variant 2). | 31 |
| `3` | Select motion `3un ` (variant 3). | 14 |

#### 0xA5: Set walk motion tag

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `motionIndex` | `uint32_t` | Index in the walk motion-name table. | 4 distinct values in the files. |

**`motionIndex` values**

| Value | Meaning | Records |
|---|---|---|
| `0` | Select motion `wlk ` (default). | 250 |
| `1` | Select motion `1lk ` (variant 1). | 175 |
| `2` | Select motion `2lk ` (variant 2). | 31 |
| `3` | Select motion `3lk ` (variant 3). | 14 |

#### 0xA6: Schedule sound-volume change

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `targetVolume` | `float` | Target volume multiplier; 0 = silent. | `0`; multiplier. |
| 0x0C | `volumeDuration` | `int32_t` | Sound-volume transition duration | `30`, `60`; frames. |

#### 0xA7: Enable constraint override

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `constraintIndex` | `int32_t` | Choose one of the actor's two constraint-override controls. | 0 and 1 select separate controls; values 2 and above select control 0. Meanings and file counts follow. |

**`constraintIndex` values**

| Value | Meaning | Records |
|---|---|---|
| `0` | Enable primary bone pairing: anchor key 0x7F with appearance constraintId. | 6 |
| `1` | Enable secondary bone pairing: anchor key 0x7E with subConstraintId. | 8 |
| `2..2147483647` | Same as 0. | 0 |

A constraint pairs two bones while building the pose. These keys come from the actor's [appearance attributes](Chunk_45.md); opcode 0x9B clears its override when the duration expires. If both override controls are clear, the actor's ordinary constraint state applies.

#### 0xA8: Disable constraint override

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `constraintIndex` | `int32_t` | Choose one of the actor's two constraint-override controls. | 0 and 1 select separate controls; values 2 and above select control 0. Meanings and file counts follow. |

**`constraintIndex` values**

| Value | Meaning | Records |
|---|---|---|
| `0` | Clear primary bone pairing: anchor key 0x7F with appearance constraintId. | 8 |
| `1` | Clear secondary bone pairing: anchor key 0x7E with subConstraintId. | 3 |
| `2..2147483647` | Same as 0. | 0 |

A constraint pairs two bones while building the pose. These keys come from the actor's [appearance attributes](Chunk_45.md); opcode 0x9B clears its override when the duration expires. If both override controls are clear, the actor's ordinary constraint state applies.

#### 0xA9: Drive first actor rotation

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `angles[0]` | `float` | Actor rotation targets X, Y, Z | `0`; degrees. |
| 0x0C | `angles[1]` | `float` | Actor rotation targets X, Y, Z | `-135`, `-90`, `45`, `90`; degrees. |
| 0x10 | `angles[2]` | `float` | Actor rotation targets X, Y, Z | `0`; degrees. |
| 0x14 | `mode` | `uint8_t` | 0 applies rotation immediately; 1 interpolates facing and rotation; other values only advance the task timer. | The client accepts the values below; counts are in the files. |
| 0x15 | `stored15` | `uint8_t[]` | Retained bytes at +0x15..+0x17. Loader copies them, but no timeline reader consumes them. Closed opcode and callee chains pass only named arguments or bounded subrecords to later tasks; skipped bytes never reach runtime fields or external APIs. | `3`; bytes per record. Byte values: `0`. |

**`mode` values**

| Value | Meaning | Records |
|---|---|---|
| `0` | Apply target rotation immediately. | 5 |
| `1` | Interpolate facing and rotation for the command duration. | 0 |
| `2..255` | Advance the timer without changing rotation. | 0 |

#### 0xAA: Drive second actor rotation

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `angles[0]` | `float` | Actor rotation targets X, Y, Z | No records in the files. |
| 0x0C | `angles[1]` | `float` | Actor rotation targets X, Y, Z | No records in the files. |
| 0x10 | `angles[2]` | `float` | Actor rotation targets X, Y, Z | No records in the files. |
| 0x14 | `mode` | `uint8_t` | 0 applies rotation immediately; 1 interpolates facing and rotation; other values only advance the task timer. | The client accepts the values below; counts are in the files. |
| variable | `storedBytes` | `uint8_t[]` | Retained bytes at +0x15 through encoded record end. Loader copies them, but no timeline reader consumes them. Closed opcode and callee chains pass only named arguments or bounded subrecords to later tasks; skipped bytes never reach runtime fields or external APIs. No corpus records exist for this opcode; this states decoder behavior for an overlong record, not an observed tail length. | No records in the files. |

**`mode` values**

| Value | Meaning | Records |
|---|---|---|
| `0` | Apply target rotation immediately. | 0 |
| `1` | Interpolate facing and rotation for the command duration. | 0 |
| `2..255` | Advance the timer without changing rotation. | 0 |

This opcode requires the second actor to exist, but applies the rotation to the first actor.

#### 0xAB: Restore default motions on actor build

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `enabled` | `uint8_t` | Argument bit 0 replaces the named actor switch. The setter stores one bit and discards all higher input bits; those bits cannot affect subsequent switch readers. | Bit flags: each number is the sum of the masks of the bits that are on. See the bits below. |
| 0x09 | `stored09` | `uint8_t[]` | Retained bytes at +0x09..+0x0B. Loader copies them, but no timeline reader consumes them. Closed opcode and callee chains pass only named arguments or bounded subrecords to later tasks; skipped bytes never reach runtime fields or external APIs. | `3`; bytes per record. Byte values: `0`. |

| Bit | Mask | Meaning | Records set |
|---|---|---|---|
| 0 | `0x00000001` | Restore default motion tags on actor build; clear keeps current tags. | 4 |
| 1..7 | `0xFE` | Input bits discarded when the setter stores only argument bit 0 into render.visibilityFlags.restoreDefaultMotionsOnActorBuild. These bits do not change the stored switch value. | 0 |

| Total | Bits it contains | Records |
|---|---|---|
| `1` | `0x00000001` | 4 |

For example, `1` = `0x00000001`: bit 0 is on.
The client copies bit 0 only: odd values enable this setting and even values clear it.

#### 0xAC: Set death-motion type

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `value` | `uint32_t` | Low two bits select death timeline: 0 = `dead`, 1 = `1ead`, 2 = `2ead`, 3 = `3ead`. | `0`, `1`; integer. |

**`value & 3` values**

| Value | Meaning | Records |
|---|---|---|
| `0` | Start death timeline `dead`. | 9 |
| `1` | Start death timeline `1ead`. | 1 |
| `2` | Start death timeline `2ead`. | 0 |
| `3` | Start death timeline `3ead`. | 0 |

Bits 2..31 have no effect; they are zero in every file.

#### 0xAD: Set look-at-height skeleton element

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `elementIndex` | `uint8_t` | [ModelPoint](Chunk_29.md) index used for the actor's look-at height. | Byte index; values in the files and special values follow. |
| 0x09 | `stored09` | `uint8_t[]` | Retained bytes at +0x09..+0x0B. Loader copies them, but no timeline reader consumes them. Closed opcode and callee chains pass only named arguments or bounded subrecords to later tasks; skipped bytes never reach runtime fields or external APIs. | `3`; bytes per record. Byte values: `0`. |

**`elementIndex` values**

| Value | Meaning | Records |
|---|---|---|
| `2` | Use ModelPoint[2] for the look-at height. | 6 |
| `12` | Use ModelPoint[12] for the look-at height. | 4 |
| `28` | Use ModelPoint[28] for the look-at height. | 1 |
| `46` | Use ModelPoint[46] for the look-at height. | 3 |
| `128` | Automatic height: use ModelPoint[7], or 80% of ModelPoint[5] for eligible leg modes 1/2. | 0 |

The ordinary indexes point into the model's [128-point array](Chunk_29.md); point 2 is the default screen/name anchor. A point's exact location comes from that model.

#### 0xAE: Select weather key table and transition

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `tableIndex` | `uint32_t` | Weather key table selector | The client accepts the values below; counts are in the files. |
| 0x0C | `transitionDuration` | `float` | Weather transition duration; multiply by 3600 game-clock ticks. | `0`, `30`; game minutes. |

**`tableIndex` values**

| Value | Meaning | Records |
|---|---|---|
| `0` | Default weather names: fine, suny, clod, mist, and the other four-letter keys. | 14 |
| `1` | Alternate weather names: fin1, sun1, clo1, mis1, and the other keys ending in 1. | 14 |
| `2..4294967295` | Use the default weather names, as for 0. | 0 |

#### 0xAF: Choose random branch gated by selected expansion bit

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `expansionBit` | `uint32_t` | Bit index in both the installed-expansion mask and the server-expansion mask; fork only when both bits are on. | The client uses `value & 31`, so 32 repeats bit 0. All 32 bit indexes follow. |

**`expansionBit` values**

| Value | Meaning | Records |
|---|---|---|
| `0` | Require mask `0x00000001` in both expansion masks. | 0 |
| `1` | Require mask `0x00000002` in both expansion masks. | 1 |
| `2` | Require mask `0x00000004` in both expansion masks. | 1 |
| `3` | Require mask `0x00000008` in both expansion masks. | 1 |
| `4` | Require mask `0x00000010` in both expansion masks. | 0 |
| `5` | Require mask `0x00000020` in both expansion masks. | 0 |
| `6` | Require mask `0x00000040` in both expansion masks. | 0 |
| `7` | Require mask `0x00000080` in both expansion masks. | 0 |
| `8` | Require mask `0x00000100` in both expansion masks. | 0 |
| `9` | Require mask `0x00000200` in both expansion masks. | 0 |
| `10` | Require mask `0x00000400` in both expansion masks. | 0 |
| `11` | Require mask `0x00000800` in both expansion masks. | 0 |
| `12` | Require mask `0x00001000` in both expansion masks. | 0 |
| `13` | Require mask `0x00002000` in both expansion masks. | 0 |
| `14` | Require mask `0x00004000` in both expansion masks. | 0 |
| `15` | Require mask `0x00008000` in both expansion masks. | 0 |
| `16` | Require mask `0x00010000` in both expansion masks. | 0 |
| `17` | Require mask `0x00020000` in both expansion masks. | 0 |
| `18` | Require mask `0x00040000` in both expansion masks. | 0 |
| `19` | Require mask `0x00080000` in both expansion masks. | 0 |
| `20` | Require mask `0x00100000` in both expansion masks. | 0 |
| `21` | Require mask `0x00200000` in both expansion masks. | 0 |
| `22` | Require mask `0x00400000` in both expansion masks. | 0 |
| `23` | Require mask `0x00800000` in both expansion masks. | 0 |
| `24` | Require mask `0x01000000` in both expansion masks. | 0 |
| `25` | Require mask `0x02000000` in both expansion masks. | 0 |
| `26` | Require mask `0x04000000` in both expansion masks. | 0 |
| `27` | Require mask `0x08000000` in both expansion masks. | 0 |
| `28` | Require mask `0x10000000` in both expansion masks. | 0 |
| `29` | Require mask `0x20000000` in both expansion masks. | 0 |
| `30` | Require mask `0x40000000` in both expansion masks. | 0 |
| `31` | Require mask `0x80000000` in both expansion masks. | 0 |

#### 0xB0: Cancel tasks owned by camera

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `resourceTag` | `uint32_t` | Four raw bytes naming a [camera](Chunk_06.md). | 808464481 to 2033267760 as a four-byte identifier; 364 distinct values; step 1. |
| 0x0C | `resourceCache` | `uint32_t` | Resolved resource handle after loading | `0`; runtime. |
| 0x10 | `stored10` | `uint8_t[]` | Retained bytes at +0x10..+0x17. Loader copies them, but no timeline reader consumes them. Closed opcode and callee chains pass only named arguments or bounded subrecords to later tasks; skipped bytes never reach runtime fields or external APIs. | `8`; bytes per record. Byte values: `0`. |

Resource-name examples in the files: `9073` (`859254841`), `c045` (`892612707`).

#### 0xB3: Play sound when configuration flag 1 is set

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `resourceTag` | `uint32_t` | Four raw bytes naming a [sound](Chunk_3D.md). | 8 distinct values in the files. |
| 0x0C | `resourceCache` | `uint32_t` | Resolved resource handle after loading | `0`; runtime. |
| 0x10 | `soundFlags` | `uint32_t` | Sound distance controls; bit 8 uses ordinary vertical separation | Bit flags: each number is the sum of the masks of the bits that are on. See the bits below. |
| 0x14 | `farDistance` | `float` | Distance from the camera beyond which the sound is silent; 0 uses the current far default (initially 30 world units). | `0`; world units. |
| 0x18 | `nearDistance` | `float` | Camera distance at which the sound begins fading; 0 uses the current near default (initially 3 world units). | `0`; world units. |
| 0x1C | `stored1C` | `uint8_t[]` | Retained bytes at +0x1C..+0x1F. Loader copies them, but no timeline reader consumes them. Closed opcode and callee chains pass only named arguments or bounded subrecords to later tasks; skipped bytes never reach runtime fields or external APIs. | `4`; bytes per record. Byte values: `0`. |

**`resourceTag` values**

| Value | Meaning | Records |
|---|---|---|
| `825255266` | [Sound](Chunk_3D.md) named `be01`. | 32 |
| `842032482` | [Sound](Chunk_3D.md) named `be02`. | 24 |
| `858809698` | [Sound](Chunk_3D.md) named `be03`. | 24 |
| `875586914` | [Sound](Chunk_3D.md) named `be04`. | 24 |
| `892364130` | [Sound](Chunk_3D.md) named `be05`. | 24 |
| `909141346` | [Sound](Chunk_3D.md) named `be06`. | 24 |
| `925918562` | [Sound](Chunk_3D.md) named `be07`. | 24 |
| `942695778` | [Sound](Chunk_3D.md) named `be08`. | 24 |

| Bit | Mask | Meaning | Records set |
|---|---|---|---|
| 8 | `0x00000100` | Use ordinary 3D distance; clear counts vertical separation three times. | 0 |
| 0, 1, 2, 3, 4, 5, 6, 7, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31 | `0xFFFFFEFF` | These input bits are discarded by the shared sound path. Only mask 0x00000100 reaches the vertical-distance selector; no other flag bit enters the sound element. | 0 |

| Total | Bits it contains | Records |
|---|---|---|
| `0` | None | 200 |

For example, `0` = `0`: no bits are on.

Special sound names `shit` and `skaz` first try a name whose first byte is ASCII `1`, `2` or `3` for the actor's corresponding model-resource type; the original name is the fallback.

#### 0xB4: Apply timed vertical anchor offset

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `verticalOffset` | `float` | Timed anchor vertical offset | `-1.5`; world units. |

#### 0xB6: Enable weapon-slot refresh

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `enabled` | `uint32_t` | Argument bit 0 replaces the named actor switch. The setter stores one bit and discards all higher input bits; those bits cannot affect subsequent switch readers. | Bit flags: each number is the sum of the masks of the bits that are on. See the bits below. |

| Bit | Mask | Meaning | Records set |
|---|---|---|---|
| 0 | `0x00000001` | Enable weapon-slot refresh; clear disables it. | 3 |
| 1..31 | `0xFFFFFFFE` | Input bits discarded when the setter stores only argument bit 0 into weaponSlotRefreshEnabled. These bits do not change the stored switch value. | 0 |

| Total | Bits it contains | Records |
|---|---|---|
| `0` | None | 5 |
| `1` | `0x00000001` | 3 |

For example, `1` = `0x00000001`: bit 0 is on.
The client copies bit 0 only: odd values enable this setting and even values clear it.

#### 0xB7: Set race override

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `value` | `uint32_t` | Actor race number; zero clears the race override. | Low 8 bits select the entity race; names and file counts follow. Without an entity, the full value is stored as the default race. |

**`value` values**

| Value | Meaning | Records |
|---|---|---|
| `0` | Clear the race override. | 0 |
| `1` | Hume male | 9 |
| `2` | Hume female | 13 |
| `3` | Elvaan male | 14 |
| `4` | Elvaan female | 5 |
| `5` | Tarutaru male | 10 |
| `6` | Tarutaru female | 7 |
| `7` | Mithra | 11 |
| `8` | Galka | 7 |
| `29` | Uses race-model resource bank 29, with skeleton resource file ID 30696 and that bank's nine-slot equipment table. This identifies the client lookup bank; no global playable-race name is assigned. | 0 |
| `30` | Uses race-model resource bank 30, with skeleton resource file ID 29912 and that bank's nine-slot equipment table. This identifies the client lookup bank; no global playable-race name is assigned. | 0 |
| `31` | Uses race-model resource bank 31, with skeleton resource file ID 30304 and that bank's nine-slot equipment table. This identifies the client lookup bank; no global playable-race name is assigned. | 0 |
| `32` | Uses race-model resource bank 32, with skeleton resource file ID 55295 and that bank's nine-slot equipment table. This identifies the client lookup bank; no global playable-race name is assigned. | 0 |
| `33` | Uses race-model resource bank 33, with skeleton resource file ID 55329 and that bank's nine-slot equipment table. This identifies the client lookup bank; no global playable-race name is assigned. | 0 |
| `34` | Uses race-model resource bank 34, with skeleton resource file ID 55363 and that bank's nine-slot equipment table. This identifies the client lookup bank; no global playable-race name is assigned. | 0 |
| `35` | Uses race-model resource bank 35, with skeleton resource file ID 55397 and that bank's nine-slot equipment table. This identifies the client lookup bank; no global playable-race name is assigned. | 0 |
| `36` | Uses race-model resource bank 36, with skeleton resource file ID 55431 and that bank's nine-slot equipment table. This identifies the client lookup bank; no global playable-race name is assigned. | 0 |
| `9..28, 37..255` | Lookup depends on actor path: positive races 9..28 and 37 or greater fall back to bank 32 in race-equipment/type-8 paths, or bank 1 in ordinary race-model loading. For actors using an attached entity race, bytes 128..255 sign-extend to negative values and bypass these positive-range checks; no valid race-bank mapping is established for that subset. | 0 |

#### 0xB8: Enable direct-motion attempt

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `value` | `uint32_t` | Argument bit 0 replaces the named actor switch. The setter stores one bit and discards all higher input bits; those bits cannot affect subsequent switch readers. | Bit flags: each number is the sum of the masks of the bits that are on. See the bits below. |

| Bit | Mask | Meaning | Records set |
|---|---|---|---|
| 0 | `0x00000001` | Enable the direct-motion attempt; clear disables it. | 42 |
| 1..31 | `0xFFFFFFFE` | Input bits discarded when the setter stores only argument bit 0 into actorFlags bit 7. These bits do not change the stored switch value. | 0 |

| Total | Bits it contains | Records |
|---|---|---|
| `1` | `0x00000001` | 42 |

For example, `1` = `0x00000001`: bit 0 is on.
The client copies bit 0 only: odd values enable this setting and even values clear it.

#### 0xB9: Enable camera request

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `enabled` | `uint32_t` | Argument bit 0 replaces the named actor switch. The setter stores one bit and discards all higher input bits; those bits cannot affect subsequent switch readers. | Bit flags: each number is the sum of the masks of the bits that are on. See the bits below. |

| Bit | Mask | Meaning | Records set |
|---|---|---|---|
| 0 | `0x00000001` | Enable camera requests; clear disables them. | 144 |
| 1..31 | `0xFFFFFFFE` | Input bits discarded when the setter stores only argument bit 0 into cameraRequestEnabled. These bits do not change the stored switch value. | 0 |

| Total | Bits it contains | Records |
|---|---|---|
| `0` | None | 6 |
| `1` | `0x00000001` | 144 |

For example, `1` = `0x00000001`: bit 0 is on.
The client copies bit 0 only: odd values enable this setting and even values clear it.

#### 0xBA: Suppress default motion

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `enabled` | `uint32_t` | Nonzero suppresses default motion. | The client accepts 0 = off and any nonzero value = on; meanings and counts follow. |

**`enabled` values**

| Value | Meaning | Records |
|---|---|---|
| `0` | Allow default motion. | 9 |
| `1` | Suppress default motion. | 655 |
| `Other nonzero values` | Suppress default motion. | 0 |

#### 0xBB: Restrict inspection

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `value` | `uint32_t` | Argument bit 0 replaces the named actor switch. The setter stores one bit and discards all higher input bits; those bits cannot affect subsequent switch readers. | Bit flags: each number is the sum of the masks of the bits that are on. See the bits below. |
| variable | `storedBytes` | `uint8_t[]` | Retained bytes at +0x0C through encoded record end. Loader copies them, but no timeline reader consumes them. Closed opcode and callee chains pass only named arguments or bounded subrecords to later tasks; skipped bytes never reach runtime fields or external APIs. No corpus records exist for this opcode; this states decoder behavior for an overlong record, not an observed tail length. | No records in the files. |

| Bit | Mask | Meaning | Records set |
|---|---|---|---|
| 0 | `0x00000001` | Restrict inspection; clear allows it. | 0 |
| 1..31 | `0xFFFFFFFE` | Input bits discarded when the setter stores only argument bit 0 into render.renderStateFlags.inspectRestricted. These bits do not change the stored switch value. | 0 |

| Total | Bits it contains | Records |
|---|---|---|
| No records in the files | None | 0 |

Opcode 0x9A uses the same encoding: `1` = `0x00000001`, as stored in its files.
The client copies bit 0 only: odd values enable this setting and even values clear it.

#### 0xBD: Set camera-look-at skeleton element

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `elementIndex` | `uint8_t` | [ModelPoint](Chunk_29.md) index used for the actor's follow-camera look-at height. | Byte index; values in the files and special values follow. |
| 0x09 | `stored09` | `uint8_t[]` | Retained bytes at +0x09..+0x0B. Loader copies them, but no timeline reader consumes them. Closed opcode and callee chains pass only named arguments or bounded subrecords to later tasks; skipped bytes never reach runtime fields or external APIs. | `3`; bytes per record. Byte values: `0`. |

**`elementIndex` values**

| Value | Meaning | Records |
|---|---|---|
| `31` | Use ModelPoint[31] for the follow-camera look-at height. | 2 |
| `128` | Automatic camera height from model bounds, with mounted and seated adjustments. | 0 |

The ordinary indexes point into the model's [128-point array](Chunk_29.md); point 2 is the default screen/name anchor. A point's exact location comes from that model.

#### 0xBE: Enable scheduler motion resource override

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `enabled` | `uint32_t` | Argument bit 0 replaces the named actor switch. The setter stores one bit and discards all higher input bits; those bits cannot affect subsequent switch readers. | Bit flags: each number is the sum of the masks of the bits that are on. See the bits below. |

| Bit | Mask | Meaning | Records set |
|---|---|---|---|
| 0 | `0x00000001` | Allow timeline resources to override system motions, including ded? and cor?; clear uses the ordinary lookup. | 0 |
| 1..31 | `0xFFFFFFFE` | Setter stores only input bit 0 into render.renderStateFlags.schedulerMotionResourceOverride. Bits 1..31 are truncated before any later motion lookup reads the switch. | 0 |

| Total | Bits it contains | Records |
|---|---|---|
| `0` | None | 188 |

For example, `0` = `0`: no bits are on.
The client copies bit 0 only: odd values enable this setting and even values clear it.

#### 0xBF: Apply delayed motion effect

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `explicitParameters` | `uint16_t` | Use explicit values instead of battle preset | The client accepts 0 = off and any nonzero value = on; meanings and counts follow. |
| 0x0A | `reverse` | `int16_t` | Reverse knockback direction and exchange the front/back reaction motions when nonzero. | 0 = ordinary direction; any nonzero signed halfword = reverse. Counts follow. |
| 0x0C | `power` | `float` | Blowback power, divided by 60 during setup | `12`; world units. |
| 0x10 | `damping` | `float` | Blowback damping | `0.125`; multiplier. |
| 0x14 | `motionDuration` | `float` | Motion and blowback duration | `0`; frames. |

**`explicitParameters` values**

| Value | Meaning | Records |
|---|---|---|
| `0` | Use the battle blowback preset (preset 1 without battle status). | 49 |
| `1` | Use power, damping and motionDuration from this command. | 0 |
| `Other nonzero values` | Use power, damping and motionDuration from this command. | 0 |

**`reverse` values**

| Value | Meaning | Records |
|---|---|---|
| `0` | Ordinary knockback direction. | 42 |
| `1` | Reverse knockback direction. | 7 |
| `Other nonzero signed halfwords` | Reverse knockback direction. | 0 |

#### 0xC0: Set zone time override

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `tickCount` | `int32_t` | Game-clock time of day; 216000 ticks = 01:00, 2160000 = 10:00, 3024000 = 14:00. | `2160000`, `3024000`; ticks. |

#### 0xC1: Enable background lighting

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `value` | `uint32_t` | Nonzero enables background lighting. | The client accepts 0 = off and any nonzero value = on; meanings and counts follow. |
| variable | `storedBytes` | `uint8_t[]` | Retained bytes at +0x0C through encoded record end. Loader copies them, but no timeline reader consumes them. Closed opcode and callee chains pass only named arguments or bounded subrecords to later tasks; skipped bytes never reach runtime fields or external APIs. No corpus records exist for this opcode; this states decoder behavior for an overlong record, not an observed tail length. | No records in the files. |

**`value` values**

| Value | Meaning | Records |
|---|---|---|
| `0` | Disable background lighting. | 0 |
| `1` | Enable background lighting. | 0 |
| `Other nonzero values` | Enable background lighting. | 0 |

#### 0xC2: Enable doll-chain motion lookup

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `value` | `uint32_t` | Argument bit 0 replaces the named actor switch. The setter stores one bit and discards all higher input bits; those bits cannot affect subsequent switch readers. | Bit flags: each number is the sum of the masks of the bits that are on. See the bits below. |

| Bit | Mask | Meaning | Records set |
|---|---|---|---|
| 0 | `0x00000001` | Enable doll-chain motion lookup; clear disables it. | 1 |
| 1..31 | `0xFFFFFFFE` | Input bits discarded when the setter stores only argument bit 0 into render.renderStateFlags.dollChainMotionLookup. These bits do not change the stored switch value. | 0 |

| Total | Bits it contains | Records |
|---|---|---|
| `1` | `0x00000001` | 1 |

For example, `1` = `0x00000001`: bit 0 is on.
The client copies bit 0 only: odd values enable this setting and even values clear it.

#### 0xC3: Set orbit tilt and bind first actor by same bytes as name

| Offset | Field | Type | Meaning | Values |
|---|---|---|---|---|
| 0x00 | `header` | `Command` | Common control, wait, and duration. | Exactly 8 bytes; common fields above. |
| 0x08 | `orbitTilt` | `int16_t` | Zone orbit tilt, same bytes also begin first actor name | `36`; degrees. |
| 0x0A | `nameTail` | `char[]` | Remaining bytes of NUL-terminated actor name beginning at +8 | ASCII bytes, NUL-terminated; stored spans [2]; `0000`. |

All named floating-point command arguments are finite; no NaN or infinity occurs.

### Stored gaps

Bytes outside the header and three record walks total 13,221,456.
Per chunk, their lengths are `0`, `4`, `8`, `12`, `24`, `28`, `32`, `36`, `40`, `44`, `48`, `52`; bytes.
Their byte values are `0`, `1`, `2`, `31`, `85`, `86`, `105`, `106`, `255`.
Keep these bytes when editing.

## Reading it

1. Read the 32-byte timeline header.
2. Convert each stream offset to a payload index by subtracting 16.
3. Walk records by their encoded size; stop each stream independently at opcode zero.
4. Read both main timing halfwords as signed.
5. Use the opcode to decode named arguments; retain the remaining bytes and all gaps.

```python
import struct
import sys

def chunks(path, wanted):
    data = open(path, 'rb').read()
    pos = 0
    while pos < len(data):
        word = struct.unpack_from('<I', data, pos + 4)[0]
        size = ((word >> 7) & 0x7FFFF) * 16
        assert size >= 16 and pos + size <= len(data)
        if word & 127 == wanted:
            yield data[pos + 16:pos + size]
        pos += size

for b in chunks(sys.argv[1], 7):
    for name, offset in zip(('init', 'main', 'end'), struct.unpack_from('<3I', b, 16)):
        p = offset - 16
        while True:
            control = struct.unpack_from('<I', b, p)[0]
            opcode, length = control & 255, ((control >> 8) & 31) * 4
            if name == 'main':
                wait, duration = struct.unpack_from('<hh', b, p + 4)
                print(name, hex(opcode), wait, duration, b[p+8:p+length].hex())
            else:
                print(name, hex(opcode), b[p+4:p+length].hex())
            if opcode == 0:
                break
            assert length >= (8 if name == 'main' else 4)
            p += length
            assert p + 4 <= len(b)
```

## Not known yet

- Going by the original PS2 source, YmCodeTag declares work in bits 13..18, padding in bits 19..30, and error_yet in bit 31. Thus bit 21 is padding; bit 31 is an authoring/error marker named error_yet. Current opcode and stride decoding uses only bits 0..12.
- Original purpose of unused initialization/end tags 0x37, 0x69, and 0x6A.
- Going by the original PS2 source, the 16 payload bytes at +0x20..+0x2F match YmScheduler::padding when initOffset is 64: ConstructFromData maps file +0x20 to object +0x40, placing file +0x30 at padding +0x50. This identifies the common header gap. Remaining gap ranges and unnamed command bytes still require original declarations; retain them.
- Going by the values, 68 denotes ordinary alpha blending and 72 denotes additive blending in shared renderer code. Actor storage is proved; complete current environment-map draw consumption remains unproved.
- Appearance names for slot-0 variants, equipment model numbers and race banks outside 1..8; their resource indexes depend on the actor model.
- Names of expansion-mask bits; the command tests the masks without naming their content.

## Client functions

Addresses identify the unpacked client image with SHA-256 `34A639904248B761AAAABA62CE480C7817AB81E53499A79F555018B1A4AEE145`.

| Address | What it does with this data |
|---|---|
| `0x10071360` | Creates type-0x07 timeline resource. |
| `0x10056AD0` | Copies attachment descriptor and variable timeline data. |
| `0x10056B50` | Resolves three stream offsets and starts eligible actorless tasks. |
| `0x10056BC0` | Reads opcode and encoded size to advance main records. |
| `0x10056DE0` | Copies the main-stream pointer into a new task. |
| `0x1005E5D0` | Returns the main-stream pointer. |
| `0x1005E2C0` | Advances one main record by its encoded size. |
| `0x1005E2E0` | Returns the command opcode. |
| `0x1005E300` | Decodes packed environment-map task argument. |
| `0x10060A00` | Reads expression operator. |
| `0x10060A10` | Reads literal kind. |
| `0x10060A20` | Reads signed integer literal. |
| `0x10060A30` | Reads floating-point literal. |
| `0x10060A40` | Reads operand selector. |
| `0x1005E320` | Reads resolved resource cache word. |
| `0x1005E330` | Reads generator resource cache word. |
| `0x1005E340` | Reads timeline resource cache word. |
| `0x1005E350` | Reads transition resource cache word. |
| `0x1005E360` | Reads camera resource cache word. |
| `0x1005E370` | Reads motion resource cache word. |
| `0x10056BE0` | Measures main-list extent using signed wait and duration. |
| `0x10056E90` | Searches initialization tags. |
| `0x10056ED0` | Searches main commands by opcode. |
| `0x10056F10` | Searches end tags. |
| `0x10056F50` | Tests end tag 1 or main command 0x52. |
| `0x10056F80` | Excludes 0xA2 from automatic actorless start. |
| `0x10057F10` | Advances task clock and executes due commands. |
| `0x100576A0` | Executes commands while catching up an elapsed timeline. |
| `0x100580B0` | Interprets all command arguments. |
| `0x10057D20` | Restarts looping timelines or ends tasks. |
| `0x1003DE40` | Skips nested conditional blocks and clears their waits. |
| `0x1005E2F0` | Returns signed command duration. |
| `0x1005E640` | Scales signed wait by task rate. |
| `0x1005E680` | Scales signed duration by task rate. |
| `0x1005E980` | Sets path-drive mode, curve cache, and direction controls. |
| `0x100629F0` | Resolves expression operand selectors. |
| `0x1001C260` | Shrinks trail edges and applies the color decrements. |
| `0x1009E180` | Selects primary, additional-effect, or spikes battle messages. |
| `0x10055BD0` | Shapes path progress with the built-in sine/cosine modes. |
| `0x1005EAB0` | Applies the path-facing mode, reverse flag and curve progress. |
| `0x100CDE50` | Selects front/back and stationary/moving damage reactions. |
| `0x100D6000` | Refreshes the indexed weapon resource and visibility state. |
| `0x100D61D0` | Enables the indexed weapon model node. |
| `0x100A97F0` | Adds 2800 to an action index before requesting its task resource. |
| `0x100A99C0` | Requests the action resource and its named timeline. |
| `0x1018D1A0` | Selects the default or alternate weather-name table. |
| `0x1005FB10` | Converts rotation targets from degrees and stores rotation mode. |
| `0x1005FC20` | Applies immediate rotation, interpolation or timer-only behavior. |
| `0x10036C70` | Applies sound-distance defaults and vertical-distance scaling. |
| `0x1001AD00` | Stores loop count and substitutes motion blend defaults. |
| `0x1001A8E0` | Repeats or ends motion from the signed loop count. |
| `0x1002A140` | Uses primary and secondary constraint bone pairings. |
| `0x100620C0` | Installs a timed actor binding and position offset. |
| `0x100C64C0` | Moves a bound actor using its attachment point or special selector. |
| `0x1003BA20` | Resolves special attachment positions 48..60. |
| `0x100D6760` | Resolves the automatic look-at-height value 128. |
| `0x1001EE60` | Uses automatic camera height for point index 128. |
| `0x10084830` | Sets or clears the race override. |
| `0x10084870` | Sets the race byte and requests an appearance rebuild. |
| `0x10084A00` | Stores the low 16 bits of an appearance slot value. |
| `0x100D3050` | Maps appearance indexes through race and model resource ranges. |
| `0x10084BC0` | Stores the two-bit death-motion selector. |
| `0x1005E0F0` | Tests an installed-expansion bit using the low five index bits. |
| `0x1005E110` | Tests the matching server-expansion bit. |
| `0x10061330` | Starts a ramp of the actor distortion amount. |
| `0x100612D0` | Applies final distortion amount and disables zero distortion. |
| `0x100618A0` | Transfers the decoded environment-map alpha mode to the actor. |
| `0x100A4A40` | Stores the environment-map alpha mode. |
| `0x10107360` | Looks up a zone name from its numeric index. |
| `0x100132B0` | Uses the screen-trail scale as a texture-coordinate crop. |
| `0x10084AD0` | Copies only argument bit 0 for the corresponding actor switch. |
| `0x1005E810` | Copies only argument bit 0 for the corresponding actor switch. |
| `0x1005E8D0` | Copies only argument bit 0 for the corresponding actor switch. |
| `0x10084AB0` | Copies only argument bit 0 for the corresponding actor switch. |
| `0x100D7040` | Copies only argument bit 0 for the corresponding actor switch. |
| `0x10084CD0` | Copies only argument bit 0 for the corresponding actor switch. |
| `0x10083320` | Copies only argument bit 0 for the corresponding actor switch. |
| `0x10084B40` | Copies only argument bit 0 for the corresponding actor switch. |

## Files

<!-- xidats:generated:begin files -->
<details><summary>Files</summary>

| File id | Path | Size (bytes) |
|---|---|---|
| 0 | `ROM/0/0.DAT` | 539776 |
| 23–27 (5 files) | `ROM/0/23.DAT` to `ROM/0/27.DAT` | 3392 to 73872 |
| 101 | `ROM3/0/0.DAT` | 6384496 |
| 103–114 (12 files) | `ROM3/0/2.DAT` to `ROM3/0/13.DAT` | 3643104 to 14650688 |
| 116–130 (15 files) | `ROM3/0/15.DAT` to `ROM3/0/29.DAT` | 4804512 to 13765248 |
| 132–135 (4 files) | `ROM3/0/31.DAT` to `ROM3/0/34.DAT` | 8537664 to 11566528 |
| 137–141 (5 files) | `ROM3/3/82.DAT` to `ROM3/5/4.DAT` | 6646656 to 14180448 |
| 143–144 (2 files) | `ROM3/5/6.DAT` to `ROM3/5/7.DAT` | 7624048 to 10248176 |
| 146–148 (3 files) | `ROM4/0/0.DAT` to `ROM4/0/2.DAT` | 7350544 to 10603376 |
| 150–152 (3 files) | `ROM4/0/3.DAT` to `ROM4/7/55.DAT` | 9087552 to 13158704 |
| 154–199 (46 files) | `ROM4/0/7.DAT` to `ROM5/0/19.DAT` | 4928224 to 15495456 |
| 201–210 (10 files) | `ROM/0/121.DAT` to `ROM/0/126.DAT` | 9335568 to 14924656 |
| 212–220 (9 files) | `ROM/0/57.DAT` to `ROM/1/2.DAT` | 8108064 to 13899792 |
| 222–226 (5 files) | `ROM2/0/3.DAT` to `ROM/0/58.DAT` | 11033104 to 14880896 |
| 229–230 (2 files) | `ROM5/0/20.DAT` to `ROM2/12/107.DAT` | 7760896 to 14711984 |
| 233 | `ROM9/0/22.DAT` | 9859952 |
| 235–238 (4 files) | `ROM2/12/109.DAT` to `ROM5/0/23.DAT` | 9314192 to 11409312 |
| 241 | `ROM/1/7.DAT` | 9878240 |
| 243 | `ROM/0/88.DAT` | 10953328 |
| 245 | `ROM/0/104.DAT` | 11274112 |
| 247–252 (6 files) | `ROM/0/61.DAT` to `ROM/0/64.DAT` | 3784816 to 11686992 |
| 255–256 (2 files) | `ROM5/0/24.DAT` to `ROM5/0/25.DAT` | 6750192 to 7895840 |
| 258–282 (25 files) | `ROM/1/9.DAT` to `ROM5/0/29.DAT` | 3321520 to 12176000 |
| 284 | `ROM/1/13.DAT` | 9800656 |
| 289–300 (12 files) | `ROM9/0/22.DAT` to `ROM/1/17.DAT` | 1766160 to 11156016 |
| 304–305 (2 files) | `ROM/1/18.DAT` to `ROM2/0/20.DAT` | 8160976 to 10153856 |
| 308 | `ROM2/12/120.DAT` | 10510736 |
| 314–317 (4 files) | `ROM4/0/33.DAT` to `ROM/254/9.DAT` | 1342112 to 13200400 |
| 319–321 (3 files) | `ROM5/0/32.DAT` to `ROM/1/25.DAT` | 1527312 to 6629456 |
| 323–325 (3 files) | `ROM/1/26.DAT` to `ROM/1/28.DAT` | 4575664 to 4970272 |
| 327–353 (27 files) | `ROM/1/29.DAT` to `ROM/258/111.DAT` | 4115408 to 10848624 |
| 356–358 (3 files) | `ROM/1/20.DAT` to `ROM/1/22.DAT` | 1051696 to 1163296 |
| 388–392 (5 files) | `ROM/1/23.DAT` to `ROM9/0/2.DAT` | 696896 to 2091648 |
| 616–617 (2 files) | `ROM2/15/122.DAT` to `ROM2/15/123.DAT` | 5357184 to 5832000 |
| 619 | `ROM2/16/2.DAT` | 7184656 |
| 640–641 (2 files) | `ROM3/0/47.DAT` to `ROM3/0/48.DAT` | 5991504 to 6518448 |
| 643–645 (3 files) | `ROM3/0/50.DAT` to `ROM3/0/52.DAT` | 4614592 to 5953232 |
| 659 | `ROM4/5/7.DAT` | 5253200 |
| 674–676 (3 files) | `ROM4/4/123.DAT` to `ROM4/4/125.DAT` | 1396832 to 1523136 |
| 678 | `ROM4/4/127.DAT` | 1008960 |
| 684 | `ROM9/5/48.DAT` | 6255408 |
| 693 | `ROM9/6/116.DAT` | 1801616 |
| 1300 | `ROM/3/2.DAT` | 543424 |
| 1304 | `ROM/3/2.DAT` | 543424 |
| 1308–1332 (25 files) | `ROM/97/58.DAT` to `ROM/3/6.DAT` | 76720 to 1494672 |
| 1336–1337 (2 files) | `ROM/3/10.DAT` to `ROM/3/11.DAT` | 225136 to 251104 |
| 1342 | `ROM/3/16.DAT` | 254416 |
| 1345–1347 (3 files) | `ROM/3/19.DAT` to `ROM/3/21.DAT` | 225136 to 276880 |
| 1350–1351 (2 files) | `ROM/3/24.DAT` to `ROM/3/25.DAT` | 5376 to 77120 |
| 1353–1355 (3 files) | `ROM/3/27.DAT` to `ROM/3/29.DAT` | 34624 to 95936 |
| 1357 | `ROM/142/100.DAT` | 134928 |
| 1360–1379 (20 files) | `ROM/3/34.DAT` to `ROM/3/53.DAT` | 147936 to 352080 |
| 1381–1383 (3 files) | `ROM/3/55.DAT` to `ROM/3/57.DAT` | 214064 to 381552 |
| 1385–1414 (30 files) | `ROM/3/59.DAT` to `ROM/3/88.DAT` | 177008 to 314368 |
| 1418–1419 (2 files) | `ROM/3/92.DAT` to `ROM/3/93.DAT` | 206544 to 208960 |
| 1422 | `ROM/3/96.DAT` | 174208 |
| 1426–1432 (7 files) | `ROM/3/100.DAT` to `ROM/3/106.DAT` | 164912 to 308368 |
| 1434–1435 (2 files) | `ROM/3/108.DAT` to `ROM/3/109.DAT` | 180880 to 180880 |
| 1438–1444 (7 files) | `ROM/3/112.DAT` to `ROM/3/118.DAT` | 194704 to 220272 |
| 1446–1455 (10 files) | `ROM/3/120.DAT` to `ROM/4/1.DAT` | 203952 to 369488 |
| 1458 | `ROM/4/4.DAT` | 197152 |
| 1462–1474 (13 files) | `ROM/4/8.DAT` to `ROM/4/20.DAT` | 175072 to 366848 |
| 1478–1483 (6 files) | `ROM/4/24.DAT` to `ROM/4/29.DAT` | 164848 to 201408 |
| 1489–1490 (2 files) | `ROM/4/35.DAT` to `ROM/4/36.DAT` | 129136 to 210320 |
| 1493–1494 (2 files) | `ROM/4/39.DAT` to `ROM/4/40.DAT` | 209696 to 225136 |
| 1499–1529 (31 files) | `ROM/4/45.DAT` to `ROM/4/75.DAT` | 251344 to 541520 |
| 1531–1534 (4 files) | `ROM/4/77.DAT` to `ROM/4/80.DAT` | 268816 to 363408 |
| 1536–1537 (2 files) | `ROM/4/82.DAT` to `ROM/4/83.DAT` | 225136 to 287440 |
| 1539 | `ROM/4/85.DAT` | 225136 |
| 1541–1817 (277 files) | `ROM/4/87.DAT` to `ROM/288/85.DAT` | 432 to 1300432 |
| 1823–1824 (2 files) | `ROM/313/36.DAT` to `ROM/313/37.DAT` | 5712 to 290480 |
| 1826–2034 (209 files) | `ROM/258/57.DAT` to `ROM/130/105.DAT` | 432 to 2064032 |
| 2038–2056 (19 files) | `ROM/4/127.DAT` to `ROM/136/51.DAT` | 245680 to 769664 |
| 2060–2062 (3 files) | `ROM/136/52.DAT` to `ROM/128/80.DAT` | 92384 to 741936 |
| 2064–2065 (2 files) | `ROM/128/82.DAT` to `ROM/128/83.DAT` | 299648 to 400992 |
| 2067 | `ROM/128/85.DAT` | 280480 |
| 2069 | `ROM/128/87.DAT` | 287312 |
| 2071–2101 (31 files) | `ROM/125/72.DAT` to `ROM/7/82.DAT` | 72832 to 1850944 |
| 2103–2111 (9 files) | `ROM/7/84.DAT` to `ROM/7/92.DAT` | 246032 to 415008 |
| 2118–2127 (10 files) | `ROM/7/99.DAT` to `ROM/7/108.DAT` | 166336 to 339760 |
| 2130–2141 (12 files) | `ROM/7/111.DAT` to `ROM/7/122.DAT` | 179728 to 401184 |
| 2148–2149 (2 files) | `ROM/8/1.DAT` to `ROM/8/2.DAT` | 196752 to 221744 |
| 2154–2155 (2 files) | `ROM/8/7.DAT` to `ROM/8/8.DAT` | 218512 to 222016 |
| 2160–2169 (10 files) | `ROM/8/13.DAT` to `ROM/8/22.DAT` | 171792 to 186336 |
| 2173–2181 (9 files) | `ROM/8/26.DAT` to `ROM/8/34.DAT` | 202000 to 230928 |
| 2222 | `ROM/8/75.DAT` | 374144 |
| 2230 | `ROM/8/83.DAT` | 364672 |
| 2254–2257 (4 files) | `ROM/8/107.DAT` to `ROM/8/110.DAT` | 157776 to 171824 |
| 2260–2269 (10 files) | `ROM/8/113.DAT` to `ROM/241/93.DAT` | 86496 to 418640 |
| 2271–2274 (4 files) | `ROM/97/88.DAT` to `ROM/119/81.DAT` | 208176 to 426336 |
| 2276–2278 (3 files) | `ROM/123/12.DAT` to `ROM/142/99.DAT` | 166288 to 357536 |
| 2281–2285 (5 files) | `ROM/142/102.DAT` to `ROM/151/28.DAT` | 227040 to 382496 |
| 2294–2298 (5 files) | `ROM/155/103.DAT` to `ROM/165/88.DAT` | 70064 to 633136 |
| 2300–2396 (97 files) | `ROM/9/5.DAT` to `ROM/9/56.DAT` | 448 to 3695280 |
| 2401–2541 (141 files) | `ROM/9/61.DAT` to `ROM/148/94.DAT` | 448 to 3115120 |
| 2543 | `ROM/148/96.DAT` | 331104 |
| 2546–2567 (22 files) | `ROM2/22/92.DAT` to `ROM2/22/113.DAT` | 448 to 2390096 |
| 2569–2570 (2 files) | `ROM2/22/115.DAT` to `ROM2/22/116.DAT` | 754944 to 754944 |
| 2572 | `ROM2/22/118.DAT` | 756544 |
| 2576–2582 (7 files) | `ROM/159/27.DAT` to `ROM2/23/0.DAT` | 630768 to 756752 |
| 2584 | `ROM2/23/2.DAT` | 633520 |
| 2587–2685 (99 files) | `ROM/156/51.DAT` to `ROM/187/11.DAT` | 448 to 2457536 |
| 2687–2705 (19 files) | `ROM/170/57.DAT` to `ROM2/16/32.DAT` | 448 to 273584 |
| 2707–2718 (12 files) | `ROM2/23/60.DAT` to `ROM2/23/71.DAT` | 230880 to 382496 |
| 2720–2726 (7 files) | `ROM/217/60.DAT` to `ROM2/16/13.DAT` | 231200 to 301136 |
| 2728 | `ROM2/16/15.DAT` | 361232 |
| 2730 | `ROM2/16/17.DAT` | 234144 |
| 2732–2737 (6 files) | `ROM2/16/19.DAT` to `ROM2/16/24.DAT` | 194624 to 283808 |
| 2741–2754 (14 files) | `ROM/261/56.DAT` to `ROM3/5/109.DAT` | 183296 to 1921776 |
| 2757 | `ROM3/5/112.DAT` | 274000 |
| 2759–2767 (9 files) | `ROM3/5/114.DAT` to `ROM3/8/22.DAT` | 230432 to 281200 |
| 2769–2774 (6 files) | `ROM3/8/24.DAT` to `ROM3/8/28.DAT` | 194624 to 506720 |
| 2778–2783 (6 files) | `ROM3/10/98.DAT` to `ROM3/10/103.DAT` | 199168 to 210256 |
| 2800–3312 (513 files) | `ROM/10/8.DAT` to `ROM/92/108.DAT` | 192 to 456672 |
| 3400–3821 (422 files) | `ROM/97/97.DAT` to `ROM/383/14.DAT` | 192 to 446896 |
| 3900–4405 (506 files) | `ROM/13/38.DAT` to `ROM/118/118.DAT` | 176 to 404912 |
| 4412–4698 (287 files) | `ROM/15/89.DAT` to `ROM/287/40.DAT` | 224 to 380736 |
| 4700–4751 (52 files) | `ROM/287/24.DAT` to `ROM/369/65.DAT` | 19264 to 331680 |
| 4912–5191 (280 files) | `ROM/16/41.DAT` to `ROM/173/111.DAT` | 464 to 1072048 |
| 5214 | `ROM/17/20.DAT` | 240 |
| 7072 | `ROM/27/82.DAT` | 1686976 |
| 7080–7108 (29 files) | `ROM/27/87.DAT` to `ROM/27/99.DAT` | 4512 to 49184 |
| 7111 | `ROM/27/102.DAT` | 31984 |
| 7368–7383 (16 files) | `ROM/28/7.DAT` to `ROM/28/22.DAT` | 51520 to 70208 |
| 7385–7464 (80 files) | `ROM/28/24.DAT` to `ROM/125/37.DAT` | 53424 to 81536 |
| 7467–7475 (9 files) | `ROM/125/85.DAT` to `ROM/128/109.DAT` | 53104 to 59280 |
| 7477–7481 (5 files) | `ROM/128/111.DAT` to `ROM/136/89.DAT` | 54384 to 66240 |
| 7483–7541 (59 files) | `ROM/131/45.DAT` to `ROM/164/102.DAT` | 54384 to 99040 |
| 7543–7624 (82 files) | `ROM/165/29.DAT` to `ROM/28/52.DAT` | 17456 to 95712 |
| 8372 | `ROM/240/76.DAT` | 42960 |
| 8392–8862 (471 files) | `ROM/29/20.DAT` to `ROM/241/113.DAT` | 1616 to 25456 |
| 8864–8903 (40 files) | `ROM/378/112.DAT` to `ROM/136/116.DAT` | 11920 to 45216 |
| 8926 | `ROM/31/29.DAT` | 14064 |
| 9438–9572 (135 files) | `ROM/31/81.DAT` to `ROM/386/99.DAT` | 1680 to 44144 |
| 9574 | `ROM/387/88.DAT` | 14368 |
| 9672–9799 (128 files) | `ROM/32/13.DAT` to `ROM/32/13.DAT` | 502688 to 794208 |
| 10056–10119 (64 files) | `ROM/32/40.DAT` to `ROM/143/9.DAT` | 1008 to 566512 |
| 10248 | `ROM/32/58.DAT` | 1678320 |
| 10256–10285 (30 files) | `ROM/32/63.DAT` to `ROM/200/78.DAT` | 30176 to 61776 |
| 10287 | `ROM/239/33.DAT` | 42864 |
| 10544–10799 (256 files) | `ROM/32/111.DAT` to `ROM/227/117.DAT` | 53120 to 122000 |
| 11548 | `ROM/240/77.DAT` | 42160 |
| 11568–12038 (471 files) | `ROM/33/124.DAT` to `ROM/241/118.DAT` | 1600 to 25456 |
| 12040–12079 (40 files) | `ROM/378/113.DAT` to `ROM/137/35.DAT` | 11920 to 45216 |
| 12102 | `ROM/36/5.DAT` | 14064 |
| 12614–12748 (135 files) | `ROM/36/57.DAT` to `ROM/386/101.DAT` | 1680 to 38928 |
| 12750 | `ROM/387/89.DAT` | 14368 |
| 12848–12975 (128 files) | `ROM/36/117.DAT` to `ROM/36/117.DAT` | 518256 to 835872 |
| 13232–13295 (64 files) | `ROM/37/13.DAT` to `ROM/143/14.DAT` | 1008 to 578592 |
| 13424 | `ROM/37/31.DAT` | 2016880 |
| 13432–13461 (30 files) | `ROM/37/36.DAT` to `ROM/137/47.DAT` | 30464 to 49616 |
| 13463 | `ROM/239/34.DAT` | 31984 |
| 13720–13744 (25 files) | `ROM/37/83.DAT` to `ROM/37/107.DAT` | 55312 to 70048 |
| 13746–13921 (176 files) | `ROM/37/109.DAT` to `ROM/186/2.DAT` | 55312 to 123376 |
| 13923–13975 (53 files) | `ROM/247/120.DAT` to `ROM/228/40.DAT` | 55312 to 97888 |
| 14724 | `ROM/240/78.DAT` | 43264 |
| 14744–15214 (471 files) | `ROM/38/92.DAT` to `ROM/241/123.DAT` | 1616 to 25456 |
| 15216–15255 (40 files) | `ROM/378/114.DAT` to `ROM/137/83.DAT` | 11920 to 45216 |
| 15278 | `ROM/40/100.DAT` | 14064 |
| 15790–15924 (135 files) | `ROM/41/24.DAT` to `ROM/386/103.DAT` | 1680 to 44464 |
| 15926 | `ROM/387/90.DAT` | 14368 |
| 16024–16151 (128 files) | `ROM/41/84.DAT` to `ROM/41/84.DAT` | 613856 to 908928 |
| 16408–16471 (64 files) | `ROM/41/114.DAT` to `ROM/143/19.DAT` | 1008 to 590016 |
| 16600 | `ROM/42/4.DAT` | 1841056 |
| 16608–16636 (29 files) | `ROM/42/9.DAT` to `ROM/42/21.DAT` | 31616 to 58544 |
| 16639 | `ROM/42/24.DAT` | 41824 |
| 16896–17151 (256 files) | `ROM/42/56.DAT` to `ROM/228/91.DAT` | 53216 to 97568 |
| 17900 | `ROM/240/79.DAT` | 42576 |
| 17920–18390 (471 files) | `ROM/43/65.DAT` to `ROM/242/0.DAT` | 1616 to 25456 |
| 18392–18431 (40 files) | `ROM/378/115.DAT` to `ROM/138/2.DAT` | 11920 to 45216 |
| 18454 | `ROM/45/73.DAT` | 14064 |
| 18966–19100 (135 files) | `ROM/45/125.DAT` to `ROM/386/105.DAT` | 1680 to 40688 |
| 19102 | `ROM/387/91.DAT` | 14368 |
| 19200–19327 (128 files) | `ROM/46/57.DAT` to `ROM/46/57.DAT` | 533744 to 851232 |
| 19584–19647 (64 files) | `ROM/46/75.DAT` to `ROM/143/24.DAT` | 8864 to 576704 |
| 19776 | `ROM/46/93.DAT` | 1688832 |
| 19784–19812 (29 files) | `ROM/46/98.DAT` to `ROM/46/110.DAT` | 39616 to 49472 |
| 19815 | `ROM/46/113.DAT` | 41488 |
| 20072–20327 (256 files) | `ROM/47/17.DAT` to `ROM/229/14.DAT` | 33984 to 82768 |
| 21076 | `ROM/240/80.DAT` | 36880 |
| 21096–21566 (471 files) | `ROM/48/26.DAT` to `ROM/242/5.DAT` | 1600 to 25456 |
| 21568–21607 (40 files) | `ROM/378/116.DAT` to `ROM/138/49.DAT` | 11920 to 45216 |
| 21630 | `ROM/50/34.DAT` | 14064 |
| 22142–22276 (135 files) | `ROM/50/87.DAT` to `ROM/386/107.DAT` | 1680 to 40304 |
| 22278 | `ROM/387/92.DAT` | 14368 |
| 22376–22503 (128 files) | `ROM/51/19.DAT` to `ROM/51/19.DAT` | 416576 to 643936 |
| 22760–22823 (64 files) | `ROM/51/37.DAT` to `ROM/143/30.DAT` | 1008 to 561120 |
| 22952–22981 (30 files) | `ROM/51/55.DAT` to `ROM/51/68.DAT` | 39360 to 42032 |
| 22983–23047 (65 files) | `ROM/51/70.DAT` to `ROM/143/34.DAT` | 1008 to 561120 |
| 23176 | `ROM/51/89.DAT` | 1921856 |
| 23184–23212 (29 files) | `ROM/51/94.DAT` to `ROM/51/106.DAT` | 32208 to 50272 |
| 23215 | `ROM/51/109.DAT` | 33424 |
| 23472–23727 (256 files) | `ROM/52/13.DAT` to `ROM/230/50.DAT` | 52944 to 103024 |
| 24476 | `ROM/240/81.DAT` | 42432 |
| 24496–24966 (471 files) | `ROM/53/22.DAT` to `ROM/242/10.DAT` | 1616 to 25456 |
| 24968–25007 (40 files) | `ROM/378/117.DAT` to `ROM/138/105.DAT` | 11920 to 45216 |
| 25030 | `ROM/55/30.DAT` | 14064 |
| 25542–25676 (135 files) | `ROM/55/82.DAT` to `ROM/386/109.DAT` | 1680 to 42032 |
| 25678 | `ROM/387/93.DAT` | 14368 |
| 25776–25903 (128 files) | `ROM/56/14.DAT` to `ROM/56/14.DAT` | 467504 to 759616 |
| 26160–26223 (64 files) | `ROM/56/41.DAT` to `ROM/143/39.DAT` | 1008 to 599376 |
| 26352 | `ROM/56/59.DAT` | 2059024 |
| 26360–26388 (29 files) | `ROM/56/64.DAT` to `ROM/56/76.DAT` | 28992 to 31232 |
| 26391 | `ROM/56/79.DAT` | 29472 |
| 26648–26903 (256 files) | `ROM/56/111.DAT` to `ROM/229/66.DAT` | 55552 to 98352 |
| 27652 | `ROM/240/82.DAT` | 43104 |
| 27672–28142 (471 files) | `ROM/57/120.DAT` to `ROM/242/15.DAT` | 1616 to 25456 |
| 28144–28183 (40 files) | `ROM/378/118.DAT` to `ROM/139/24.DAT` | 11920 to 45216 |
| 28206 | `ROM/60/0.DAT` | 14064 |
| 28718–28852 (135 files) | `ROM/60/52.DAT` to `ROM/386/111.DAT` | 1680 to 41040 |
| 28854 | `ROM/387/94.DAT` | 14368 |
| 28952–29079 (128 files) | `ROM/60/112.DAT` to `ROM/60/112.DAT` | 480176 to 774544 |
| 29336–29399 (64 files) | `ROM/61/8.DAT` to `ROM/143/44.DAT` | 1008 to 593664 |
| 29912 | `ROM/61/58.DAT` | 70192 |
| 30304 | `ROM/61/85.DAT` | 91168 |
| 30696 | `ROM/61/110.DAT` | 69600 |
| 30704–30745 (42 files) | `ROM/61/111.DAT` to `ROM/62/16.DAT` | 624 to 94096 |
| 30748 | `ROM/62/19.DAT` | 10496 |
| 30750–30760 (11 files) | `ROM/62/21.DAT` to `ROM/130/56.DAT` | 1632 to 32432 |
| 30763 | `ROM2/14/97.DAT` | 11680 |
| 30765–30794 (30 files) | `ROM3/4/21.DAT` to `ROM/62/65.DAT` | 2832 to 39616 |
| 30796–30798 (3 files) | `ROM/62/67.DAT` to `ROM/62/69.DAT` | 3376 to 30320 |
| 30800 | `ROM/62/71.DAT` | 864 |
| 30802–30803 (2 files) | `ROM/62/73.DAT` to `ROM/139/56.DAT` | 336 to 13520 |
| 30805–30825 (21 files) | `ROM/139/57.DAT` to `ROM/139/63.DAT` | 2480 to 47472 |
| 30827–30828 (2 files) | `ROM/139/65.DAT` to `ROM/139/66.DAT` | 21104 to 62768 |
| 30830–30861 (32 files) | `ROM/139/68.DAT` to `ROM3/4/40.DAT` | 5424 to 57776 |
| 30864–30873 (10 files) | `ROM3/4/43.DAT` to `ROM3/8/49.DAT` | 4656 to 40320 |
| 30875–30924 (50 files) | `ROM3/8/51.DAT` to `ROM2/19/111.DAT` | 1632 to 76240 |
| 30926–30927 (2 files) | `ROM2/19/113.DAT` to `ROM2/19/114.DAT` | 8496 to 17584 |
| 30930–30964 (35 files) | `ROM2/19/117.DAT` to `ROM/160/31.DAT` | 576 to 86288 |
| 30966–31025 (60 files) | `ROM/160/33.DAT` to `ROM4/4/107.DAT` | 3728 to 1294400 |
| 32104 | `ROM/68/76.DAT` | 87024 |
| 32109–32110 (2 files) | `ROM/68/81.DAT` to `ROM/68/82.DAT` | 51200 to 253968 |
| 32114–32120 (7 files) | `ROM/68/86.DAT` to `ROM/128/6.DAT` | 75376 to 308656 |
| 32122–32126 (5 files) | `ROM/128/8.DAT` to `ROM/68/98.DAT` | 103120 to 324240 |
| 32128–32129 (2 files) | `ROM/128/10.DAT` to `ROM/68/101.DAT` | 118496 to 141136 |
| 32133–32134 (2 files) | `ROM/128/11.DAT` to `ROM/68/106.DAT` | 138032 to 254128 |
| 32139–32140 (2 files) | `ROM/68/111.DAT` to `ROM/68/112.DAT` | 36624 to 139344 |
| 32158–32161 (4 files) | `ROM/100/16.DAT` to `ROM/69/5.DAT` | 121840 to 311168 |
| 32164–32169 (6 files) | `ROM/69/8.DAT` to `ROM/69/13.DAT` | 92176 to 536816 |
| 32174–32175 (2 files) | `ROM/69/18.DAT` to `ROM/69/19.DAT` | 52336 to 424304 |
| 32179–32181 (3 files) | `ROM/69/23.DAT` to `ROM/69/25.DAT` | 96576 to 409616 |
| 32184–32192 (9 files) | `ROM/69/28.DAT` to `ROM/69/36.DAT` | 55376 to 337616 |
| 32194–32195 (2 files) | `ROM/69/38.DAT` to `ROM/69/39.DAT` | 199216 to 246784 |
| 32199–32204 (6 files) | `ROM/69/43.DAT` to `ROM/69/48.DAT` | 119392 to 295024 |
| 32209–32212 (4 files) | `ROM/69/53.DAT` to `ROM/69/56.DAT` | 34096 to 383024 |
| 32214–32215 (2 files) | `ROM/69/58.DAT` to `ROM/69/59.DAT` | 195888 to 265920 |
| 32219–32226 (8 files) | `ROM/69/63.DAT` to `ROM/69/70.DAT` | 86752 to 306864 |
| 32229–32231 (3 files) | `ROM/69/73.DAT` to `ROM/69/75.DAT` | 258800 to 396064 |
| 32234–32236 (3 files) | `ROM/69/78.DAT` to `ROM/69/80.DAT` | 30016 to 169360 |
| 32239 | `ROM/69/83.DAT` | 430016 |
| 32244–32252 (9 files) | `ROM/69/88.DAT` to `ROM/69/96.DAT` | 40352 to 351312 |
| 32254 | `ROM/69/98.DAT` | 278128 |
| 32259–32260 (2 files) | `ROM/69/103.DAT` to `ROM/69/104.DAT` | 145504 to 235056 |
| 32264–32265 (2 files) | `ROM/69/108.DAT` to `ROM/69/109.DAT` | 60496 to 172560 |
| 32269–32280 (12 files) | `ROM/69/113.DAT` to `ROM/69/124.DAT` | 36240 to 334528 |
| 32283–32287 (5 files) | `ROM/100/17.DAT` to `ROM/70/3.DAT` | 119776 to 202960 |
| 32289–32296 (8 files) | `ROM/70/5.DAT` to `ROM/70/12.DAT` | 54640 to 478672 |
| 32304–32310 (7 files) | `ROM/70/20.DAT` to `ROM/70/26.DAT` | 80464 to 392912 |
| 32319–32322 (4 files) | `ROM/70/35.DAT` to `ROM/70/38.DAT` | 64976 to 220800 |
| 32324–32344 (21 files) | `ROM/70/40.DAT` to `ROM/70/57.DAT` | 8096 to 293088 |
| 32347–32371 (25 files) | `ROM/70/60.DAT` to `ROM/70/84.DAT` | 4400 to 446032 |
| 32380–32385 (6 files) | `ROM/70/93.DAT` to `ROM/70/98.DAT` | 275232 to 343712 |
| 32394–32395 (2 files) | `ROM/122/34.DAT` to `ROM/122/35.DAT` | 83504 to 83504 |
| 32400–32413 (14 files) | `ROM/70/113.DAT` to `ROM/70/126.DAT` | 95808 to 458800 |
| 32420–32425 (6 files) | `ROM/71/5.DAT` to `ROM/71/10.DAT` | 61136 to 296992 |
| 32428–32429 (2 files) | `ROM/122/36.DAT` to `ROM/122/37.DAT` | 135648 to 135648 |
| 32440–32457 (18 files) | `ROM/71/25.DAT` to `ROM/71/42.DAT` | 83520 to 595104 |
| 32460–32477 (18 files) | `ROM/71/45.DAT` to `ROM/71/62.DAT` | 35104 to 323648 |
| 32480–32489 (10 files) | `ROM/71/65.DAT` to `ROM/71/74.DAT` | 86032 to 413520 |
| 32500–32509 (10 files) | `ROM/71/85.DAT` to `ROM/71/94.DAT` | 33024 to 255760 |
| 32512–32514 (3 files) | `ROM/122/44.DAT` to `ROM3/4/44.DAT` | 69040 to 281776 |
| 32519–32538 (20 files) | `ROM/222/26.DAT` to `ROM3/4/68.DAT` | 53632 to 474384 |
| 32544–32557 (14 files) | `ROM3/4/74.DAT` to `ROM3/4/87.DAT` | 102624 to 519280 |
| 32559–32590 (32 files) | `ROM3/4/89.DAT` to `ROM3/4/120.DAT` | 68592 to 551440 |
| 32594–32601 (8 files) | `ROM3/4/124.DAT` to `ROM3/5/123.DAT` | 11472 to 560608 |
| 32603–32608 (6 files) | `ROM3/8/60.DAT` to `ROM3/8/65.DAT` | 200048 to 499056 |
| 32611–32615 (5 files) | `ROM3/8/68.DAT` to `ROM3/8/72.DAT` | 73024 to 521760 |
| 32712–32727 (16 files) | `ROM/72/67.DAT` to `ROM/122/45.DAT` | 129712 to 436592 |
| 32729–32747 (19 files) | `ROM/122/47.DAT` to `ROM/122/49.DAT` | 70688 to 448880 |
| 32750–32778 (29 files) | `ROM/72/105.DAT` to `ROM/73/5.DAT` | 27136 to 496512 |
| 32780–32781 (2 files) | `ROM/73/7.DAT` to `ROM/73/8.DAT` | 39696 to 429376 |
| 33013 | `ROM/74/107.DAT` | 166816 |
| 33015 | `ROM/74/109.DAT` | 125456 |
| 33042–33046 (5 files) | `ROM/75/8.DAT` to `ROM/75/12.DAT` | 43792 to 152704 |
| 33065 | `ROM/75/31.DAT` | 146688 |
| 33081 | `ROM/75/47.DAT` | 142448 |
| 33091 | `ROM/75/57.DAT` | 72544 |
| 33096 | `ROM/75/62.DAT` | 74464 |
| 33106 | `ROM/75/72.DAT` | 44512 |
| 33123–33124 (2 files) | `ROM/75/89.DAT` to `ROM/75/90.DAT` | 52880 to 91376 |
| 33126 | `ROM/75/92.DAT` | 31376 |
| 33176 | `ROM/76/14.DAT` | 79264 |
| 33180 | `ROM/76/18.DAT` | 54240 |
| 33193 | `ROM/76/28.DAT` | 560 |
| 33227–33483 (257 files) | `ROM/76/29.DAT` to `ROM/76/123.DAT` | 160 to 859504 |
| 33543 | `ROM/76/123.DAT` | 160 |
| 33588 | `ROM/76/123.DAT` | 160 |
| 33618 | `ROM/76/123.DAT` | 160 |
| 33648 | `ROM/76/123.DAT` | 160 |
| 33663 | `ROM/76/123.DAT` | 160 |
| 33669–33672 (4 files) | `ROM/77/75.DAT` to `ROM/77/78.DAT` | 160 to 160 |
| 33674–33683 (10 files) | `ROM/76/123.DAT` to `ROM/76/123.DAT` | 160 to 160 |
| 33715 | `ROM/76/123.DAT` | 160 |
| 33737–33739 (3 files) | `ROM/76/123.DAT` to `ROM/77/79.DAT` | 160 to 160 |
| 33799 | `ROM/77/79.DAT` | 160 |
| 33844 | `ROM/77/79.DAT` | 160 |
| 33874 | `ROM/77/79.DAT` | 160 |
| 33904 | `ROM/77/79.DAT` | 160 |
| 33919 | `ROM/77/79.DAT` | 160 |
| 33925–33928 (4 files) | `ROM/78/31.DAT` to `ROM/78/34.DAT` | 160 to 160 |
| 33930–33939 (10 files) | `ROM/77/79.DAT` to `ROM/77/79.DAT` | 160 to 160 |
| 33971 | `ROM/77/79.DAT` | 160 |
| 33993–34251 (259 files) | `ROM/77/79.DAT` to `ROM/78/119.DAT` | 160 to 899168 |
| 34311 | `ROM/78/119.DAT` | 160 |
| 34356 | `ROM/78/119.DAT` | 160 |
| 34386 | `ROM/78/119.DAT` | 160 |
| 34416 | `ROM/78/119.DAT` | 160 |
| 34431 | `ROM/78/119.DAT` | 160 |
| 34437–34451 (15 files) | `ROM/79/71.DAT` to `ROM/78/119.DAT` | 160 to 160 |
| 34483 | `ROM/78/119.DAT` | 160 |
| 34497–34507 (11 files) | `ROM/78/119.DAT` to `ROM/79/75.DAT` | 160 to 160 |
| 34567 | `ROM/79/75.DAT` | 160 |
| 34612 | `ROM/79/75.DAT` | 160 |
| 34642 | `ROM/79/75.DAT` | 160 |
| 34672 | `ROM/79/75.DAT` | 160 |
| 34687 | `ROM/79/75.DAT` | 160 |
| 34693–34707 (15 files) | `ROM/80/27.DAT` to `ROM/79/75.DAT` | 160 to 160 |
| 34739 | `ROM/79/75.DAT` | 160 |
| 34753–35019 (267 files) | `ROM/79/75.DAT` to `ROM/80/116.DAT` | 160 to 896976 |
| 35079 | `ROM/80/116.DAT` | 160 |
| 35124 | `ROM/80/116.DAT` | 160 |
| 35154 | `ROM/80/116.DAT` | 160 |
| 35184 | `ROM/80/116.DAT` | 160 |
| 35199 | `ROM/80/116.DAT` | 160 |
| 35205–35208 (4 files) | `ROM/81/68.DAT` to `ROM/81/71.DAT` | 160 to 160 |
| 35210–35219 (10 files) | `ROM/80/116.DAT` to `ROM/80/116.DAT` | 160 to 160 |
| 35251 | `ROM/80/116.DAT` | 160 |
| 35274–35275 (2 files) | `ROM/80/116.DAT` to `ROM/81/73.DAT` | 160 to 160 |
| 35335 | `ROM/81/73.DAT` | 160 |
| 35380 | `ROM/81/73.DAT` | 160 |
| 35410 | `ROM/81/73.DAT` | 160 |
| 35440 | `ROM/81/73.DAT` | 160 |
| 35455 | `ROM/81/73.DAT` | 160 |
| 35461–35464 (4 files) | `ROM/82/25.DAT` to `ROM/82/28.DAT` | 160 to 160 |
| 35466–35475 (10 files) | `ROM/81/73.DAT` to `ROM/81/73.DAT` | 160 to 160 |
| 35507 | `ROM/81/73.DAT` | 160 |
| 35530–35787 (258 files) | `ROM/81/73.DAT` to `ROM/82/114.DAT` | 160 to 874944 |
| 35847 | `ROM/82/114.DAT` | 160 |
| 35892 | `ROM/82/114.DAT` | 160 |
| 35922 | `ROM/82/114.DAT` | 160 |
| 35952 | `ROM/82/114.DAT` | 160 |
| 35967 | `ROM/82/114.DAT` | 160 |
| 35973–35987 (15 files) | `ROM/83/66.DAT` to `ROM/82/114.DAT` | 160 to 160 |
| 36019 | `ROM/82/114.DAT` | 160 |
| 36033–36043 (11 files) | `ROM/82/114.DAT` to `ROM/83/70.DAT` | 160 to 160 |
| 36103 | `ROM/83/70.DAT` | 160 |
| 36148 | `ROM/83/70.DAT` | 160 |
| 36178 | `ROM/83/70.DAT` | 160 |
| 36208 | `ROM/83/70.DAT` | 160 |
| 36223 | `ROM/83/70.DAT` | 160 |
| 36229–36243 (15 files) | `ROM/84/22.DAT` to `ROM/83/70.DAT` | 160 to 160 |
| 36275 | `ROM/83/70.DAT` | 160 |
| 36289–36555 (267 files) | `ROM/83/70.DAT` to `ROM/84/110.DAT` | 160 to 853184 |
| 36615 | `ROM/84/110.DAT` | 160 |
| 36660 | `ROM/84/110.DAT` | 160 |
| 36690 | `ROM/84/110.DAT` | 160 |
| 36720 | `ROM/84/110.DAT` | 160 |
| 36735 | `ROM/84/110.DAT` | 160 |
| 36741–36744 (4 files) | `ROM/85/62.DAT` to `ROM/85/65.DAT` | 160 to 160 |
| 36746–36755 (10 files) | `ROM/84/110.DAT` to `ROM/84/110.DAT` | 160 to 160 |
| 36787 | `ROM/84/110.DAT` | 160 |
| 36809–36811 (3 files) | `ROM/84/110.DAT` to `ROM/85/66.DAT` | 160 to 160 |
| 36871 | `ROM/85/66.DAT` | 160 |
| 36916 | `ROM/85/66.DAT` | 160 |
| 36946 | `ROM/85/66.DAT` | 160 |
| 36976 | `ROM/85/66.DAT` | 160 |
| 36991 | `ROM/85/66.DAT` | 160 |
| 36997–37000 (4 files) | `ROM/86/18.DAT` to `ROM/86/21.DAT` | 160 to 160 |
| 37002–37011 (10 files) | `ROM/85/66.DAT` to `ROM/85/66.DAT` | 160 to 160 |
| 37043 | `ROM/85/66.DAT` | 160 |
| 37065–37323 (259 files) | `ROM/85/66.DAT` to `ROM/86/106.DAT` | 160 to 908656 |
| 37383 | `ROM/86/106.DAT` | 160 |
| 37428 | `ROM/86/106.DAT` | 160 |
| 37458 | `ROM/86/106.DAT` | 160 |
| 37488 | `ROM/86/106.DAT` | 160 |
| 37503 | `ROM/86/106.DAT` | 160 |
| 37509–37512 (4 files) | `ROM/87/58.DAT` to `ROM/87/61.DAT` | 160 to 160 |
| 37514–37523 (10 files) | `ROM/86/106.DAT` to `ROM/86/106.DAT` | 160 to 160 |
| 37555 | `ROM/86/106.DAT` | 160 |
| 37577–37579 (3 files) | `ROM/86/106.DAT` to `ROM/87/62.DAT` | 160 to 160 |
| 37639 | `ROM/87/62.DAT` | 160 |
| 37684 | `ROM/87/62.DAT` | 160 |
| 37714 | `ROM/87/62.DAT` | 160 |
| 37744 | `ROM/87/62.DAT` | 160 |
| 37759 | `ROM/87/62.DAT` | 160 |
| 37765–37768 (4 files) | `ROM/88/14.DAT` to `ROM/88/17.DAT` | 160 to 160 |
| 37770–37779 (10 files) | `ROM/87/62.DAT` to `ROM/87/62.DAT` | 160 to 160 |
| 37811 | `ROM/87/62.DAT` | 160 |
| 37833–38091 (259 files) | `ROM/87/62.DAT` to `ROM/88/102.DAT` | 160 to 888960 |
| 38151 | `ROM/88/102.DAT` | 160 |
| 38196 | `ROM/88/102.DAT` | 160 |
| 38226 | `ROM/88/102.DAT` | 160 |
| 38256 | `ROM/88/102.DAT` | 160 |
| 38271 | `ROM/88/102.DAT` | 160 |
| 38277–38280 (4 files) | `ROM/89/54.DAT` to `ROM/89/57.DAT` | 160 to 160 |
| 38282–38291 (10 files) | `ROM/88/102.DAT` to `ROM/88/102.DAT` | 160 to 160 |
| 38323 | `ROM/88/102.DAT` | 160 |
| 38345–38347 (3 files) | `ROM/88/102.DAT` to `ROM/89/58.DAT` | 160 to 160 |
| 38407 | `ROM/89/58.DAT` | 160 |
| 38452 | `ROM/89/58.DAT` | 160 |
| 38482 | `ROM/89/58.DAT` | 160 |
| 38512 | `ROM/89/58.DAT` | 160 |
| 38527 | `ROM/89/58.DAT` | 160 |
| 38533–38536 (4 files) | `ROM/90/10.DAT` to `ROM/90/13.DAT` | 160 to 160 |
| 38538–38547 (10 files) | `ROM/89/58.DAT` to `ROM/89/58.DAT` | 160 to 160 |
| 38579 | `ROM/89/58.DAT` | 160 |
| 38601–38608 (8 files) | `ROM/89/58.DAT` to `ROM/351/61.DAT` | 160 to 611888 |
| 38699–38704 (6 files) | `ROM/90/20.DAT` to `ROM/351/64.DAT` | 141280 to 580448 |
| 38795–38800 (6 files) | `ROM/90/26.DAT` to `ROM/351/67.DAT` | 197856 to 903376 |
| 38891–38896 (6 files) | `ROM/90/32.DAT` to `ROM/351/70.DAT` | 153280 to 809696 |
| 38987–38992 (6 files) | `ROM/90/38.DAT` to `ROM/351/73.DAT` | 161808 to 666592 |
| 39083–39088 (6 files) | `ROM/90/44.DAT` to `ROM/351/76.DAT` | 169312 to 772672 |
| 39179–39184 (6 files) | `ROM/90/50.DAT` to `ROM/351/79.DAT` | 141424 to 731776 |
| 39246 | `ROM/213/86.DAT` | 270064 |
| 39275–39290 (16 files) | `ROM/90/56.DAT` to `ROM/5/77.DAT` | 3712 to 304320 |
| 39307–39530 (224 files) | `ROM/90/58.DAT` to `ROM/91/2.DAT` | 67616 to 241824 |
| 40431–40558 (128 files) | `ROM/108/100.DAT` to `ROM/108/100.DAT` | 257600 to 344400 |
| 40815–40942 (128 files) | `ROM/108/112.DAT` to `ROM/108/112.DAT` | 497312 to 593264 |
| 41221 | `ROM/31/29.DAT` | 14064 |
| 41258–41259 (2 files) | `ROM/273/6.DAT` to `ROM/273/7.DAT` | 39216 to 40912 |
| 41263 | `ROM/108/124.DAT` | 12688 |
| 41275–41290 (16 files) | `ROM/108/125.DAT` to `ROM/109/12.DAT` | 10896 to 14544 |
| 41299–41315 (17 files) | `ROM/109/13.DAT` to `ROM/109/29.DAT` | 10816 to 16544 |
| 41356–41392 (37 files) | `ROM/109/30.DAT` to `ROM/109/66.DAT` | 10448 to 14624 |
| 41417–41487 (71 files) | `ROM/109/67.DAT` to `ROM/110/9.DAT` | 11104 to 17360 |
| 41506 | `ROM/110/10.DAT` | 15024 |
| 41508–41514 (7 files) | `ROM/110/11.DAT` to `ROM/110/17.DAT` | 10448 to 13712 |
| 41516 | `ROM/110/18.DAT` | 6736 |
| 41519 | `ROM/142/7.DAT` | 18320 |
| 41533 | `ROM/142/8.DAT` | 14640 |
| 41535 | `ROM/142/9.DAT` | 11248 |
| 41542–41543 (2 files) | `ROM/142/10.DAT` to `ROM/142/11.DAT` | 10704 to 16560 |
| 41545–41546 (2 files) | `ROM/142/12.DAT` to `ROM/142/13.DAT` | 10896 to 12400 |
| 41552–41553 (2 files) | `ROM/145/72.DAT` to `ROM/148/1.DAT` | 12448 to 14128 |
| 41557–41559 (3 files) | `ROM/150/102.DAT` to `ROM/149/80.DAT` | 13616 to 14832 |
| 41566 | `ROM/152/14.DAT` | 12160 |
| 41570 | `ROM/158/66.DAT` | 13664 |
| 41572–41574 (3 files) | `ROM/159/99.DAT` to `ROM/164/25.DAT` | 15392 to 18736 |
| 41578–41583 (6 files) | `ROM/164/26.DAT` to `ROM/170/126.DAT` | 12864 to 21376 |
| 41586 | `ROM/171/91.DAT` | 12256 |
| 41588–41589 (2 files) | `ROM/171/92.DAT` to `ROM/171/93.DAT` | 10272 to 12384 |
| 41593–41601 (9 files) | `ROM/172/40.DAT` to `ROM/183/97.DAT` | 8832 to 18384 |
| 41603 | `ROM/184/96.DAT` | 23168 |
| 41608–41612 (5 files) | `ROM/200/40.DAT` to `ROM/203/94.DAT` | 12864 to 18224 |
| 41614 | `ROM/203/95.DAT` | 14864 |
| 41617–41621 (5 files) | `ROM/203/96.DAT` to `ROM/203/100.DAT` | 12208 to 16640 |
| 41625–41627 (3 files) | `ROM/203/126.DAT` to `ROM/205/85.DAT` | 15280 to 20208 |
| 41629–41630 (2 files) | `ROM/210/95.DAT` to `ROM/210/96.DAT` | 12240 to 13008 |
| 41632 | `ROM/210/97.DAT` | 13248 |
| 41636 | `ROM/210/98.DAT` | 11248 |
| 41638 | `ROM/210/99.DAT` | 13600 |
| 41644–41646 (3 files) | `ROM/211/88.DAT` to `ROM/211/90.DAT` | 11344 to 22032 |
| 41648–41649 (2 files) | `ROM/217/31.DAT` to `ROM/219/40.DAT` | 12864 to 16736 |
| 41653 | `ROM/220/32.DAT` | 20224 |
| 41655 | `ROM/221/0.DAT` | 15824 |
| 41658–41659 (2 files) | `ROM/227/31.DAT` to `ROM/227/32.DAT` | 15568 to 19840 |
| 41664–41665 (2 files) | `ROM/245/77.DAT` to `ROM/242/18.DAT` | 19424 to 20960 |
| 41667 | `ROM/245/78.DAT` | 18720 |
| 41711–41838 (128 files) | `ROM/110/19.DAT` to `ROM/110/19.DAT` | 243904 to 356384 |
| 42095–42222 (128 files) | `ROM/110/31.DAT` to `ROM/110/31.DAT` | 507968 to 584848 |
| 42501 | `ROM/36/5.DAT` | 14064 |
| 42538–42539 (2 files) | `ROM/274/14.DAT` to `ROM/274/15.DAT` | 39216 to 40912 |
| 42543 | `ROM/110/43.DAT` | 12688 |
| 42555–42570 (16 files) | `ROM/110/44.DAT` to `ROM/110/59.DAT` | 10896 to 14560 |
| 42579–42595 (17 files) | `ROM/110/60.DAT` to `ROM/110/76.DAT` | 10816 to 16560 |
| 42636–42672 (37 files) | `ROM/110/77.DAT` to `ROM/110/113.DAT` | 10480 to 14640 |
| 42697–42767 (71 files) | `ROM/110/114.DAT` to `ROM/111/56.DAT` | 11120 to 17392 |
| 42786 | `ROM/111/57.DAT` | 15024 |
| 42788–42794 (7 files) | `ROM/111/58.DAT` to `ROM/111/64.DAT` | 10448 to 13712 |
| 42796 | `ROM/111/65.DAT` | 6736 |
| 42799 | `ROM/142/15.DAT` | 18320 |
| 42813 | `ROM/142/16.DAT` | 14640 |
| 42815 | `ROM/142/17.DAT` | 11248 |
| 42822–42823 (2 files) | `ROM/142/18.DAT` to `ROM/142/19.DAT` | 10704 to 16560 |
| 42825–42826 (2 files) | `ROM/142/20.DAT` to `ROM/142/21.DAT` | 10896 to 12400 |
| 42832–42833 (2 files) | `ROM/145/73.DAT` to `ROM/148/2.DAT` | 12448 to 14128 |
| 42837–42839 (3 files) | `ROM/150/105.DAT` to `ROM/149/82.DAT` | 13616 to 14832 |
| 42846 | `ROM/152/15.DAT` | 12160 |
| 42850 | `ROM/158/67.DAT` | 13664 |
| 42852–42854 (3 files) | `ROM/159/100.DAT` to `ROM/164/28.DAT` | 15392 to 18736 |
| 42858–42863 (6 files) | `ROM/164/29.DAT` to `ROM/170/127.DAT` | 12864 to 21376 |
| 42866 | `ROM/171/96.DAT` | 12256 |
| 42868–42869 (2 files) | `ROM/171/97.DAT` to `ROM/171/98.DAT` | 10272 to 12384 |
| 42873–42881 (9 files) | `ROM/172/43.DAT` to `ROM/183/100.DAT` | 8832 to 18384 |
| 42883 | `ROM/184/97.DAT` | 23168 |
| 42888–42892 (5 files) | `ROM/200/44.DAT` to `ROM/205/86.DAT` | 12864 to 18224 |
| 42894 | `ROM/205/87.DAT` | 14864 |
| 42897–42901 (5 files) | `ROM/205/88.DAT` to `ROM/205/92.DAT` | 12208 to 16640 |
| 42905–42907 (3 files) | `ROM/205/93.DAT` to `ROM/205/95.DAT` | 15280 to 20208 |
| 42909–42910 (2 files) | `ROM/210/101.DAT` to `ROM/210/102.DAT` | 12240 to 13008 |
| 42912 | `ROM/210/103.DAT` | 13248 |
| 42916 | `ROM/210/104.DAT` | 11248 |
| 42918 | `ROM/210/105.DAT` | 13600 |
| 42924–42926 (3 files) | `ROM/211/91.DAT` to `ROM/211/93.DAT` | 11344 to 22032 |
| 42928–42929 (2 files) | `ROM/218/31.DAT` to `ROM/219/41.DAT` | 12864 to 16736 |
| 42933 | `ROM/220/33.DAT` | 20224 |
| 42935 | `ROM/221/1.DAT` | 15824 |
| 42938–42939 (2 files) | `ROM/227/33.DAT` to `ROM/227/34.DAT` | 15568 to 19840 |
| 42944–42945 (2 files) | `ROM/245/81.DAT` to `ROM/242/20.DAT` | 19424 to 20960 |
| 42947 | `ROM/245/82.DAT` | 18720 |
| 42991–43118 (128 files) | `ROM/111/66.DAT` to `ROM/111/66.DAT` | 303568 to 341712 |
| 43375–43502 (128 files) | `ROM/111/78.DAT` to `ROM/111/78.DAT` | 579008 to 624656 |
| 43781 | `ROM/40/100.DAT` | 14064 |
| 43818–43819 (2 files) | `ROM/274/19.DAT` to `ROM/274/20.DAT` | 39216 to 40912 |
| 43823 | `ROM/111/90.DAT` | 12688 |
| 43835–43850 (16 files) | `ROM/111/91.DAT` to `ROM/111/106.DAT` | 10896 to 14544 |
| 43859–43875 (17 files) | `ROM/111/107.DAT` to `ROM/111/123.DAT` | 10816 to 16544 |
| 43916–43952 (37 files) | `ROM/111/124.DAT` to `ROM/112/32.DAT` | 10448 to 14624 |
| 43977–44047 (71 files) | `ROM/112/33.DAT` to `ROM/112/103.DAT` | 11104 to 17360 |
| 44066 | `ROM/112/104.DAT` | 15024 |
| 44068–44074 (7 files) | `ROM/112/105.DAT` to `ROM/112/111.DAT` | 10448 to 13712 |
| 44076 | `ROM/112/112.DAT` | 6736 |
| 44079 | `ROM/142/23.DAT` | 18320 |
| 44093 | `ROM/142/24.DAT` | 14640 |
| 44095 | `ROM/142/25.DAT` | 11248 |
| 44102–44103 (2 files) | `ROM/142/26.DAT` to `ROM/142/27.DAT` | 10704 to 16560 |
| 44105–44106 (2 files) | `ROM/142/28.DAT` to `ROM/142/29.DAT` | 10896 to 12400 |
| 44112–44113 (2 files) | `ROM/145/74.DAT` to `ROM/148/3.DAT` | 12448 to 14128 |
| 44117–44119 (3 files) | `ROM/150/108.DAT` to `ROM/149/84.DAT` | 13616 to 14832 |
| 44126 | `ROM/152/16.DAT` | 12160 |
| 44130 | `ROM/158/68.DAT` | 13664 |
| 44132–44134 (3 files) | `ROM/159/101.DAT` to `ROM/164/31.DAT` | 15392 to 18736 |
| 44138–44143 (6 files) | `ROM/164/32.DAT` to `ROM/171/0.DAT` | 12864 to 21376 |
| 44146 | `ROM/171/101.DAT` | 12256 |
| 44148–44149 (2 files) | `ROM/171/102.DAT` to `ROM/171/103.DAT` | 10272 to 12384 |
| 44153–44161 (9 files) | `ROM/172/46.DAT` to `ROM/183/103.DAT` | 8832 to 18384 |
| 44163 | `ROM/184/98.DAT` | 23168 |
| 44168–44172 (5 files) | `ROM/200/48.DAT` to `ROM/205/98.DAT` | 12864 to 18224 |
| 44174 | `ROM/205/99.DAT` | 14864 |
| 44177–44181 (5 files) | `ROM/205/100.DAT` to `ROM/205/104.DAT` | 12208 to 16640 |
| 44185–44187 (3 files) | `ROM/205/105.DAT` to `ROM/205/107.DAT` | 15280 to 20208 |
| 44189–44190 (2 files) | `ROM/210/107.DAT` to `ROM/210/108.DAT` | 12240 to 13008 |
| 44192 | `ROM/210/109.DAT` | 13248 |
| 44196 | `ROM/210/110.DAT` | 11248 |
| 44198 | `ROM/210/111.DAT` | 13600 |
| 44204–44206 (3 files) | `ROM/211/94.DAT` to `ROM/211/96.DAT` | 11344 to 22032 |
| 44208–44209 (2 files) | `ROM/218/32.DAT` to `ROM/219/42.DAT` | 12864 to 16736 |
| 44213 | `ROM/220/34.DAT` | 20224 |
| 44215 | `ROM/221/2.DAT` | 15824 |
| 44218–44219 (2 files) | `ROM/227/35.DAT` to `ROM/227/36.DAT` | 15568 to 19840 |
| 44224–44225 (2 files) | `ROM/245/85.DAT` to `ROM/242/22.DAT` | 19424 to 20960 |
| 44227 | `ROM/245/86.DAT` | 18720 |
| 44271–44398 (128 files) | `ROM/112/113.DAT` to `ROM/112/113.DAT` | 279776 to 325936 |
| 44655–44782 (128 files) | `ROM/112/119.DAT` to `ROM/112/119.DAT` | 528544 to 687168 |
| 45061 | `ROM/45/73.DAT` | 14064 |
| 45098–45099 (2 files) | `ROM/274/24.DAT` to `ROM/274/25.DAT` | 39216 to 40912 |
| 45103 | `ROM/112/125.DAT` | 12688 |
| 45115–45130 (16 files) | `ROM/112/126.DAT` to `ROM/113/13.DAT` | 10896 to 14544 |
| 45139–45155 (17 files) | `ROM/113/14.DAT` to `ROM/113/30.DAT` | 10816 to 16544 |
| 45196–45232 (37 files) | `ROM/113/31.DAT` to `ROM/113/67.DAT` | 10448 to 14624 |
| 45257–45327 (71 files) | `ROM/113/68.DAT` to `ROM/114/10.DAT` | 11104 to 17360 |
| 45346 | `ROM/114/11.DAT` | 15024 |
| 45348–45354 (7 files) | `ROM/114/12.DAT` to `ROM/114/18.DAT` | 10448 to 13712 |
| 45356 | `ROM/114/19.DAT` | 6736 |
| 45359 | `ROM/142/31.DAT` | 18320 |
| 45373 | `ROM/142/32.DAT` | 14640 |
| 45375 | `ROM/142/33.DAT` | 11248 |
| 45382–45383 (2 files) | `ROM/142/34.DAT` to `ROM/142/35.DAT` | 10704 to 16560 |
| 45385–45386 (2 files) | `ROM/142/36.DAT` to `ROM/142/37.DAT` | 10896 to 12400 |
| 45392–45393 (2 files) | `ROM/145/75.DAT` to `ROM/148/4.DAT` | 12448 to 14128 |
| 45397–45399 (3 files) | `ROM/150/111.DAT` to `ROM/149/86.DAT` | 13616 to 14832 |
| 45406 | `ROM/152/17.DAT` | 12160 |
| 45410 | `ROM/158/69.DAT` | 13664 |
| 45412–45414 (3 files) | `ROM/159/102.DAT` to `ROM/162/102.DAT` | 15392 to 18736 |
| 45418–45423 (6 files) | `ROM/164/34.DAT` to `ROM/171/1.DAT` | 12864 to 21376 |
| 45426 | `ROM/171/106.DAT` | 12256 |
| 45428–45429 (2 files) | `ROM/171/107.DAT` to `ROM/171/108.DAT` | 10272 to 12384 |
| 45433–45441 (9 files) | `ROM/172/49.DAT` to `ROM/183/106.DAT` | 8832 to 18384 |
| 45443 | `ROM/184/99.DAT` | 23168 |
| 45448–45452 (5 files) | `ROM/200/52.DAT` to `ROM/205/110.DAT` | 12864 to 18224 |
| 45454 | `ROM/205/111.DAT` | 14864 |
| 45457–45461 (5 files) | `ROM/205/112.DAT` to `ROM/205/116.DAT` | 12208 to 16640 |
| 45465–45467 (3 files) | `ROM/205/117.DAT` to `ROM/205/119.DAT` | 15280 to 20208 |
| 45469–45470 (2 files) | `ROM/210/113.DAT` to `ROM/210/114.DAT` | 12240 to 13008 |
| 45472 | `ROM/210/115.DAT` | 13248 |
| 45476 | `ROM/210/116.DAT` | 11248 |
| 45478 | `ROM/210/117.DAT` | 13600 |
| 45484–45486 (3 files) | `ROM/211/97.DAT` to `ROM/211/99.DAT` | 11344 to 22032 |
| 45488–45489 (2 files) | `ROM/218/33.DAT` to `ROM/219/43.DAT` | 12864 to 16736 |
| 45493 | `ROM/220/35.DAT` | 20224 |
| 45495 | `ROM/221/3.DAT` | 15824 |
| 45498–45499 (2 files) | `ROM/227/37.DAT` to `ROM/227/38.DAT` | 15568 to 19840 |
| 45504–45505 (2 files) | `ROM/245/89.DAT` to `ROM/242/24.DAT` | 19424 to 20960 |
| 45507 | `ROM/245/90.DAT` | 18720 |
| 45551–45678 (128 files) | `ROM/114/20.DAT` to `ROM/114/20.DAT` | 204832 to 284704 |
| 45935–46062 (128 files) | `ROM/114/29.DAT` to `ROM/114/29.DAT` | 432336 to 505232 |
| 46341 | `ROM/50/34.DAT` | 14064 |
| 46378–46379 (2 files) | `ROM/274/29.DAT` to `ROM/274/30.DAT` | 39216 to 40912 |
| 46383 | `ROM/114/38.DAT` | 12688 |
| 46395–46410 (16 files) | `ROM/114/39.DAT` to `ROM/114/54.DAT` | 10896 to 14544 |
| 46419–46435 (17 files) | `ROM/114/55.DAT` to `ROM/114/71.DAT` | 10816 to 16544 |
| 46476–46512 (37 files) | `ROM/114/72.DAT` to `ROM/114/108.DAT` | 10448 to 14624 |
| 46537–46607 (71 files) | `ROM/114/109.DAT` to `ROM/115/51.DAT` | 11104 to 17360 |
| 46626 | `ROM/115/52.DAT` | 15024 |
| 46628–46634 (7 files) | `ROM/115/53.DAT` to `ROM/115/59.DAT` | 10448 to 13712 |
| 46636 | `ROM/115/60.DAT` | 6736 |
| 46639 | `ROM/142/39.DAT` | 18320 |
| 46653 | `ROM/142/40.DAT` | 14640 |
| 46655 | `ROM/142/41.DAT` | 11248 |
| 46662–46663 (2 files) | `ROM/142/42.DAT` to `ROM/142/43.DAT` | 10704 to 16560 |
| 46665–46666 (2 files) | `ROM/142/44.DAT` to `ROM/142/45.DAT` | 10896 to 12400 |
| 46672–46673 (2 files) | `ROM/145/76.DAT` to `ROM/148/5.DAT` | 12448 to 14128 |
| 46677–46679 (3 files) | `ROM/150/114.DAT` to `ROM/149/88.DAT` | 13616 to 14832 |
| 46686 | `ROM/152/18.DAT` | 12160 |
| 46690 | `ROM/158/70.DAT` | 13664 |
| 46692–46694 (3 files) | `ROM/159/103.DAT` to `ROM/164/36.DAT` | 15392 to 18736 |
| 46698–46703 (6 files) | `ROM/164/37.DAT` to `ROM/171/2.DAT` | 12864 to 21376 |
| 46706 | `ROM/171/111.DAT` | 12256 |
| 46708–46709 (2 files) | `ROM/171/112.DAT` to `ROM/171/113.DAT` | 10272 to 12384 |
| 46713–46721 (9 files) | `ROM/172/52.DAT` to `ROM/183/109.DAT` | 8832 to 18384 |
| 46723 | `ROM/184/100.DAT` | 23168 |
| 46728–46732 (5 files) | `ROM/200/56.DAT` to `ROM/205/122.DAT` | 12864 to 18224 |
| 46734 | `ROM/205/123.DAT` | 14864 |
| 46737–46741 (5 files) | `ROM/205/124.DAT` to `ROM/206/0.DAT` | 12208 to 16640 |
| 46745–46747 (3 files) | `ROM/206/1.DAT` to `ROM/206/3.DAT` | 15280 to 20208 |
| 46749–46750 (2 files) | `ROM/210/119.DAT` to `ROM/210/120.DAT` | 12240 to 13008 |
| 46752 | `ROM/210/121.DAT` | 13248 |
| 46756 | `ROM/210/122.DAT` | 11248 |
| 46758 | `ROM/210/123.DAT` | 13600 |
| 46764–46766 (3 files) | `ROM/211/100.DAT` to `ROM/211/102.DAT` | 11344 to 22032 |
| 46768–46769 (2 files) | `ROM/218/34.DAT` to `ROM/219/44.DAT` | 12864 to 16736 |
| 46773 | `ROM/220/36.DAT` | 20224 |
| 46775 | `ROM/221/4.DAT` | 15824 |
| 46778–46779 (2 files) | `ROM/227/39.DAT` to `ROM/227/40.DAT` | 15568 to 19840 |
| 46784–46785 (2 files) | `ROM/245/93.DAT` to `ROM/242/26.DAT` | 19424 to 20960 |
| 46787 | `ROM/245/94.DAT` | 18720 |
| 46831–46958 (128 files) | `ROM/115/61.DAT` to `ROM/115/61.DAT` | 259712 to 349520 |
| 47215–47342 (128 files) | `ROM/115/73.DAT` to `ROM/115/73.DAT` | 491664 to 584464 |
| 47621 | `ROM/55/30.DAT` | 14064 |
| 47658–47659 (2 files) | `ROM/274/34.DAT` to `ROM/274/35.DAT` | 39216 to 40912 |
| 47663 | `ROM/115/85.DAT` | 12688 |
| 47675–47690 (16 files) | `ROM/115/86.DAT` to `ROM/115/101.DAT` | 10896 to 14544 |
| 47699–47715 (17 files) | `ROM/115/102.DAT` to `ROM/115/118.DAT` | 10816 to 16544 |
| 47756–47792 (37 files) | `ROM/115/119.DAT` to `ROM/116/27.DAT` | 10448 to 14624 |
| 47817–47887 (71 files) | `ROM/116/28.DAT` to `ROM/116/98.DAT` | 11104 to 17360 |
| 47906 | `ROM/116/99.DAT` | 15024 |
| 47908–47914 (7 files) | `ROM/116/100.DAT` to `ROM/116/106.DAT` | 10448 to 13712 |
| 47916 | `ROM/116/107.DAT` | 6736 |
| 47919 | `ROM/142/47.DAT` | 18320 |
| 47933 | `ROM/142/48.DAT` | 14640 |
| 47935 | `ROM/142/49.DAT` | 11248 |
| 47942–47943 (2 files) | `ROM/142/50.DAT` to `ROM/142/51.DAT` | 10704 to 16560 |
| 47945–47946 (2 files) | `ROM/142/52.DAT` to `ROM/142/53.DAT` | 10896 to 12400 |
| 47952–47953 (2 files) | `ROM/145/77.DAT` to `ROM/148/6.DAT` | 12448 to 14128 |
| 47957–47959 (3 files) | `ROM/150/117.DAT` to `ROM/149/90.DAT` | 13616 to 14832 |
| 47966 | `ROM/152/19.DAT` | 12160 |
| 47970 | `ROM/158/71.DAT` | 13664 |
| 47972–47974 (3 files) | `ROM/159/104.DAT` to `ROM/164/39.DAT` | 15392 to 18736 |
| 47978–47983 (6 files) | `ROM/164/40.DAT` to `ROM/171/3.DAT` | 12864 to 21376 |
| 47986 | `ROM/171/116.DAT` | 12256 |
| 47988–47989 (2 files) | `ROM/171/117.DAT` to `ROM/171/118.DAT` | 10272 to 12384 |
| 47993–48001 (9 files) | `ROM/172/55.DAT` to `ROM/183/112.DAT` | 8832 to 18384 |
| 48003 | `ROM/184/101.DAT` | 23168 |
| 48008–48012 (5 files) | `ROM/200/60.DAT` to `ROM/206/6.DAT` | 12864 to 18224 |
| 48014 | `ROM/206/7.DAT` | 14864 |
| 48017–48021 (5 files) | `ROM/206/8.DAT` to `ROM/206/12.DAT` | 12208 to 16640 |
| 48025–48027 (3 files) | `ROM/206/13.DAT` to `ROM/206/15.DAT` | 15280 to 20208 |
| 48029–48030 (2 files) | `ROM/210/125.DAT` to `ROM/210/126.DAT` | 12240 to 13008 |
| 48032 | `ROM/210/127.DAT` | 13248 |
| 48036 | `ROM/211/0.DAT` | 11248 |
| 48038 | `ROM/211/1.DAT` | 13600 |
| 48044–48046 (3 files) | `ROM/211/103.DAT` to `ROM/211/105.DAT` | 11344 to 22032 |
| 48048–48049 (2 files) | `ROM/218/35.DAT` to `ROM/219/45.DAT` | 12864 to 16736 |
| 48053 | `ROM/220/37.DAT` | 20224 |
| 48055 | `ROM/221/5.DAT` | 15824 |
| 48058–48059 (2 files) | `ROM/227/41.DAT` to `ROM/227/42.DAT` | 15568 to 19840 |
| 48064–48065 (2 files) | `ROM/245/97.DAT` to `ROM/242/28.DAT` | 19424 to 20960 |
| 48067 | `ROM/245/98.DAT` | 18720 |
| 48111–48238 (128 files) | `ROM/116/108.DAT` to `ROM/116/108.DAT` | 267168 to 344320 |
| 48495–48622 (128 files) | `ROM/116/117.DAT` to `ROM/116/117.DAT` | 513488 to 637824 |
| 48901 | `ROM/60/0.DAT` | 14064 |
| 48938–48939 (2 files) | `ROM/274/39.DAT` to `ROM/274/40.DAT` | 39216 to 40912 |
| 48943 | `ROM/116/126.DAT` | 12688 |
| 48955–48970 (16 files) | `ROM/116/127.DAT` to `ROM/117/14.DAT` | 10896 to 14544 |
| 48979–48995 (17 files) | `ROM/117/15.DAT` to `ROM/117/31.DAT` | 10816 to 16544 |
| 49036–49072 (37 files) | `ROM/117/32.DAT` to `ROM/117/68.DAT` | 10448 to 14624 |
| 49097–49167 (71 files) | `ROM/117/69.DAT` to `ROM/118/11.DAT` | 11104 to 17360 |
| 49186 | `ROM/118/12.DAT` | 15024 |
| 49188–49194 (7 files) | `ROM/118/13.DAT` to `ROM/118/19.DAT` | 10448 to 13712 |
| 49196 | `ROM/118/20.DAT` | 6736 |
| 49199 | `ROM/142/55.DAT` | 18320 |
| 49213 | `ROM/142/56.DAT` | 14640 |
| 49215 | `ROM/142/57.DAT` | 11248 |
| 49222–49223 (2 files) | `ROM/142/58.DAT` to `ROM/142/59.DAT` | 10704 to 16560 |
| 49225–49226 (2 files) | `ROM/142/60.DAT` to `ROM/142/61.DAT` | 10896 to 12400 |
| 49232–49233 (2 files) | `ROM/145/78.DAT` to `ROM/148/7.DAT` | 12448 to 14128 |
| 49237–49239 (3 files) | `ROM/150/120.DAT` to `ROM/149/92.DAT` | 13616 to 14832 |
| 49246 | `ROM/152/20.DAT` | 12160 |
| 49250 | `ROM/158/72.DAT` | 13664 |
| 49252–49254 (3 files) | `ROM/159/105.DAT` to `ROM/164/42.DAT` | 15392 to 18736 |
| 49258–49263 (6 files) | `ROM/164/43.DAT` to `ROM/171/4.DAT` | 12864 to 21376 |
| 49266 | `ROM/171/121.DAT` | 12256 |
| 49268–49269 (2 files) | `ROM/171/122.DAT` to `ROM/171/123.DAT` | 10272 to 12384 |
| 49273–49281 (9 files) | `ROM/172/58.DAT` to `ROM/183/115.DAT` | 8832 to 18384 |
| 49283 | `ROM/184/102.DAT` | 23168 |
| 49288–49292 (5 files) | `ROM/200/64.DAT` to `ROM/206/18.DAT` | 12864 to 18224 |
| 49294 | `ROM/206/19.DAT` | 14864 |
| 49297–49301 (5 files) | `ROM/206/20.DAT` to `ROM/206/24.DAT` | 12208 to 16640 |
| 49305–49307 (3 files) | `ROM/206/25.DAT` to `ROM/206/27.DAT` | 15280 to 20208 |
| 49309–49310 (2 files) | `ROM/211/3.DAT` to `ROM/211/4.DAT` | 12240 to 13008 |
| 49312 | `ROM/211/5.DAT` | 13248 |
| 49316 | `ROM/211/6.DAT` | 11248 |
| 49318 | `ROM/211/7.DAT` | 13600 |
| 49324–49326 (3 files) | `ROM/211/106.DAT` to `ROM/211/108.DAT` | 11344 to 22032 |
| 49328–49329 (2 files) | `ROM/218/36.DAT` to `ROM/219/46.DAT` | 12864 to 16736 |
| 49333 | `ROM/220/38.DAT` | 20224 |
| 49335 | `ROM/221/6.DAT` | 15824 |
| 49338–49339 (2 files) | `ROM/227/43.DAT` to `ROM/227/44.DAT` | 15568 to 19840 |
| 49344–49345 (2 files) | `ROM/245/101.DAT` to `ROM/242/30.DAT` | 19424 to 20960 |
| 49347 | `ROM/245/102.DAT` | 18720 |
| 49391–49576 (186 files) | `ROM/118/21.DAT` to `ROM/363/35.DAT` | 16576 to 526512 |
| 49647–49662 (16 files) | `ROM2/0/73.DAT` to `ROM2/0/88.DAT` | 33696 to 675520 |
| 49665–49666 (2 files) | `ROM2/20/0.DAT` to `ROM2/0/91.DAT` | 282480 to 369408 |
| 49671–49679 (9 files) | `ROM2/0/96.DAT` to `ROM2/0/104.DAT` | 114144 to 634032 |
| 49681–49682 (2 files) | `ROM2/20/1.DAT` to `ROM2/20/2.DAT` | 240800 to 686160 |
| 49686–49687 (2 files) | `ROM2/24/19.DAT` to `ROM2/24/20.DAT` | 25248 to 346608 |
| 49689 | `ROM2/20/9.DAT` | 264832 |
| 49701–49704 (4 files) | `ROM2/20/21.DAT` to `ROM2/20/24.DAT` | 94688 to 394704 |
| 49706–49711 (6 files) | `ROM2/20/26.DAT` to `ROM2/20/31.DAT` | 34496 to 389248 |
| 49716 | `ROM2/20/36.DAT` | 20352 |
| 49723–49724 (2 files) | `ROM2/20/43.DAT` to `ROM2/20/44.DAT` | 110736 to 813152 |
| 49728–49739 (12 files) | `ROM2/20/48.DAT` to `ROM2/20/59.DAT` | 33616 to 1095056 |
| 49744–49789 (46 files) | `ROM2/0/71.DAT` to `ROM3/8/113.DAT` | 13152 to 695872 |
| 49791–49805 (15 files) | `ROM3/9/54.DAT` to `ROM3/9/119.DAT` | 82624 to 344784 |
| 49808 | `ROM3/9/122.DAT` | 40240 |
| 49811–49813 (3 files) | `ROM3/10/112.DAT` to `ROM3/10/114.DAT` | 303376 to 784560 |
| 49815–49816 (2 files) | `ROM3/10/116.DAT` to `ROM/147/0.DAT` | 291856 to 389248 |
| 49819–49839 (21 files) | `ROM/150/123.DAT` to `ROM/151/18.DAT` | 13984 to 426912 |
| 49841 | `ROM/151/20.DAT` | 17440 |
| 49843 | `ROM/151/22.DAT` | 14304 |
| 49845 | `ROM/151/24.DAT` | 17808 |
| 49847 | `ROM/151/26.DAT` | 19040 |
| 49849–49868 (20 files) | `ROM/151/87.DAT` to `ROM/151/106.DAT` | 17520 to 355056 |
| 49870–49876 (7 files) | `ROM/151/108.DAT` to `ROM/151/114.DAT` | 42704 to 362992 |
| 49879–49921 (43 files) | `ROM/151/117.DAT` to `ROM/156/69.DAT` | 416 to 885040 |
| 49923–49939 (17 files) | `ROM/156/74.DAT` to `ROM/160/40.DAT` | 94656 to 450240 |
| 49941 | `ROM/160/42.DAT` | 269184 |
| 49943–50008 (66 files) | `ROM/70/69.DAT` to `ROM/168/117.DAT` | 13296 to 525456 |
| 50010–50011 (2 files) | `ROM/168/119.DAT` to `ROM/168/120.DAT` | 198000 to 235376 |
| 50013–50075 (63 files) | `ROM/169/54.DAT` to `ROM/173/85.DAT` | 121744 to 760592 |
| 50077–50082 (6 files) | `ROM/173/87.DAT` to `ROM/175/53.DAT` | 108464 to 380640 |
| 50084–50110 (27 files) | `ROM/175/55.DAT` to `ROM/180/67.DAT` | 118176 to 484048 |
| 50113–50125 (13 files) | `ROM/180/70.DAT` to `ROM/180/86.DAT` | 67152 to 400624 |
| 50128–50136 (9 files) | `ROM/180/92.DAT` to `ROM/180/100.DAT` | 184880 to 338096 |
| 50140–50606 (467 files) | `ROM/181/23.DAT` to `ROM/249/115.DAT` | 176 to 712816 |
| 50608–51157 (550 files) | `ROM/249/117.DAT` to `ROM/262/125.DAT` | 288 to 563200 |
| 51183–51438 (256 files) | `ROM/10/9.DAT` to `ROM/171/14.DAT` | 176 to 1570240 |
| 51447–51465 (19 files) | `ROM/216/42.DAT` to `ROM/301/99.DAT` | 100880 to 573920 |
| 51467 | `ROM/304/111.DAT` | 254640 |
| 51469–51470 (2 files) | `ROM/304/113.DAT` to `ROM/306/117.DAT` | 220608 to 222112 |
| 51477–51478 (2 files) | `ROM/355/27.DAT` to `ROM/352/98.DAT` | 53024 to 104608 |
| 51503 | `ROM/184/108.DAT` | 153856 |
| 51555 | `ROM/222/82.DAT` | 144592 |
| 51687 | `ROM/76/14.DAT` | 79264 |
| 51691 | `ROM/76/18.DAT` | 54240 |
| 51796–52652 (857 files) | `ROM/184/39.DAT` to `ROM6/0/18.DAT` | 336 to 4330432 |
| 52654–52721 (68 files) | `ROM7/0/7.DAT` to `ROM/372/19.DAT` | 13520 to 4032416 |
| 52725–52736 (12 files) | `ROM/309/3.DAT` to `ROM/313/68.DAT` | 65168 to 637008 |
| 52739–52774 (36 files) | `ROM/320/79.DAT` to `ROM/384/122.DAT` | 14608 to 1209472 |
| 52785–52788 (4 files) | `ROM/333/35.DAT` to `ROM/375/109.DAT` | 67072 to 116736 |
| 52795–53002 (208 files) | `ROM9/0/28.DAT` to `ROM9/1/107.DAT` | 464 to 2220288 |
| 53005–53263 (259 files) | `ROM9/1/110.DAT` to `ROM/380/27.DAT` | 448 to 3687392 |
| 55295–55296 (2 files) | `ROM/169/11.DAT` to `ROM/372/29.DAT` | 135600 to 135600 |
| 55329–55330 (2 files) | `ROM/169/11.DAT` to `ROM/169/11.DAT` | 135600 to 135600 |
| 55363–55364 (2 files) | `ROM/169/11.DAT` to `ROM/169/11.DAT` | 135600 to 135600 |
| 55397–55398 (2 files) | `ROM/169/11.DAT` to `ROM/169/11.DAT` | 135600 to 135600 |
| 55431–55432 (2 files) | `ROM/169/11.DAT` to `ROM/169/11.DAT` | 135600 to 135600 |
| 56585–56610 (26 files) | `ROM/16/41.DAT` to `ROM/372/36.DAT` | 8416 to 254864 |
| 56614 | `ROM/371/13.DAT` | 50272 |
| 56685–56939 (255 files) | `ROM/10/9.DAT` to `ROM/214/58.DAT` | 320 to 1349488 |
| 56941–56942 (2 files) | `ROM/180/105.DAT` to `ROM/180/106.DAT` | 7680 to 71856 |
| 56946–56967 (22 files) | `ROM/180/110.DAT` to `ROM/181/3.DAT` | 7968 to 81424 |
| 56972–56979 (8 files) | `ROM/181/8.DAT` to `ROM/181/15.DAT` | 4896 to 88256 |
| 56982–56985 (4 files) | `ROM/181/18.DAT` to `ROM/185/36.DAT` | 25504 to 63408 |
| 56989–57014 (26 files) | `ROM/186/67.DAT` to `ROM/191/27.DAT` | 7808 to 85552 |
| 57018–57031 (14 files) | `ROM/191/31.DAT` to `ROM/204/6.DAT` | 26224 to 81824 |
| 57035–57037 (3 files) | `ROM/204/10.DAT` to `ROM/204/12.DAT` | 15696 to 26208 |
| 57039–57048 (10 files) | `ROM/204/14.DAT` to `ROM/213/43.DAT` | 1008 to 73760 |
| 57055–57064 (10 files) | `ROM/213/50.DAT` to `ROM/213/59.DAT` | 7296 to 66896 |
| 57075–57082 (8 files) | `ROM/213/92.DAT` to `ROM/216/12.DAT` | 23312 to 51408 |
| 57088–57098 (11 files) | `ROM/216/18.DAT` to `ROM/216/28.DAT` | 10080 to 72800 |
| 57100–57111 (12 files) | `ROM/216/36.DAT` to `ROM/219/118.DAT` | 6592 to 75696 |
| 57113–57119 (7 files) | `ROM/219/120.DAT` to `ROM/219/126.DAT` | 10800 to 34800 |
| 57121–57140 (20 files) | `ROM/220/0.DAT` to `ROM/222/47.DAT` | 1200 to 76880 |
| 57142–57204 (63 files) | `ROM/222/49.DAT` to `ROM/241/3.DAT` | 1664 to 76544 |
| 57210 | `ROM/241/9.DAT` | 14000 |
| 57215–57222 (8 files) | `ROM/261/115.DAT` to `ROM/280/34.DAT` | 5520 to 45904 |
| 57241–57245 (5 files) | `ROM/174/42.DAT` to `ROM/174/47.DAT` | 26608 to 111856 |
| 57250 | `ROM/175/68.DAT` | 35952 |
| 57253 | `ROM/198/44.DAT` | 37808 |
| 57255–57272 (18 files) | `ROM/174/42.DAT` to `ROM/174/42.DAT` | 79120 to 79120 |
| 57305–57309 (5 files) | `ROM/174/43.DAT` to `ROM/184/18.DAT` | 36592 to 165520 |
| 57314 | `ROM/184/20.DAT` | 49952 |
| 57317 | `ROM/198/45.DAT` | 50688 |
| 57319–57336 (18 files) | `ROM/174/43.DAT` to `ROM/174/43.DAT` | 114480 to 114480 |
| 57369–57386 (18 files) | `ROM/181/56.DAT` to `ROM/181/115.DAT` | 94032 to 569408 |
| 57389 | `ROM/181/118.DAT` | 210832 |
| 57391–57418 (28 files) | `ROM/181/120.DAT` to `ROM/182/64.DAT` | 40288 to 550640 |
| 57420–57427 (8 files) | `ROM/184/26.DAT` to `ROM/184/35.DAT` | 126048 to 326480 |
| 57429–57470 (42 files) | `ROM/184/37.DAT` to `ROM/185/27.DAT` | 79264 to 460208 |
| 57472–57483 (12 files) | `ROM/185/40.DAT` to `ROM/185/51.DAT` | 78816 to 448320 |
| 57487–57491 (5 files) | `ROM/185/55.DAT` to `ROM/185/59.DAT` | 100512 to 327264 |
| 57493–57498 (6 files) | `ROM/185/61.DAT` to `ROM/185/66.DAT` | 83840 to 408464 |
| 57500–57527 (28 files) | `ROM/186/33.DAT` to `ROM/186/88.DAT` | 2160 to 357248 |
| 57531–57538 (8 files) | `ROM/186/92.DAT` to `ROM/187/7.DAT` | 11664 to 370528 |
| 57544–57547 (4 files) | `ROM/187/27.DAT` to `ROM/187/30.DAT` | 148192 to 214416 |
| 57549–57557 (9 files) | `ROM/187/35.DAT` to `ROM/187/55.DAT` | 166112 to 332544 |
| 57559 | `ROM/187/79.DAT` | 174224 |
| 57562–57567 (6 files) | `ROM/187/101.DAT` to `ROM/188/13.DAT` | 159600 to 332288 |
| 57571–57578 (8 files) | `ROM/188/22.DAT` to `ROM/188/43.DAT` | 38304 to 313856 |
| 57593–57607 (15 files) | `ROM/188/81.DAT` to `ROM/188/95.DAT` | 104128 to 445072 |
| 57609–57627 (19 files) | `ROM/188/97.DAT` to `ROM/188/115.DAT` | 27888 to 392928 |
| 57629–57631 (3 files) | `ROM/188/117.DAT` to `ROM/188/119.DAT` | 203616 to 261120 |
| 57633–57639 (7 files) | `ROM/188/121.DAT` to `ROM/188/127.DAT` | 186048 to 362032 |
| 57641–57677 (37 files) | `ROM/189/1.DAT` to `ROM/196/39.DAT` | 28832 to 716976 |
| 57679–57684 (6 files) | `ROM/196/41.DAT` to `ROM/196/46.DAT` | 175792 to 296480 |
| 57688–57695 (8 files) | `ROM/196/50.DAT` to `ROM/196/58.DAT` | 121680 to 401232 |
| 57697–57709 (13 files) | `ROM/197/2.DAT` to `ROM/197/14.DAT` | 211232 to 480320 |
| 57712–57726 (15 files) | `ROM/197/17.DAT` to `ROM/197/31.DAT` | 139808 to 551968 |
| 57730–57731 (2 files) | `ROM/197/35.DAT` to `ROM/197/36.DAT` | 168224 to 309872 |
| 57736–57746 (11 files) | `ROM/197/41.DAT` to `ROM/197/51.DAT` | 110560 to 329120 |
| 57749–57768 (20 files) | `ROM/197/54.DAT` to `ROM/197/93.DAT` | 143312 to 486384 |
| 57770–57773 (4 files) | `ROM/197/95.DAT` to `ROM/197/98.DAT` | 200704 to 381120 |
| 57776–57794 (19 files) | `ROM/199/99.DAT` to `ROM/201/10.DAT` | 117568 to 475056 |
| 57797–57820 (24 files) | `ROM/201/79.DAT` to `ROM/201/102.DAT` | 5488 to 446528 |
| 57825–57826 (2 files) | `ROM/201/107.DAT` to `ROM/201/108.DAT` | 318096 to 375216 |
| 57829–57832 (4 files) | `ROM/201/111.DAT` to `ROM/201/114.DAT` | 163296 to 332592 |
| 57835–57836 (2 files) | `ROM/201/117.DAT` to `ROM/201/118.DAT` | 234224 to 235568 |
| 57838–57856 (19 files) | `ROM/201/120.DAT` to `ROM/202/10.DAT` | 131296 to 416512 |
| 57858–57861 (4 files) | `ROM/202/12.DAT` to `ROM/202/15.DAT` | 117472 to 270880 |
| 57863–57871 (9 files) | `ROM/202/17.DAT` to `ROM/202/25.DAT` | 90368 to 265504 |
| 57873–57880 (8 files) | `ROM/202/30.DAT` to `ROM/202/37.DAT` | 123824 to 565872 |
| 58041–58087 (47 files) | `ROM/191/54.DAT` to `ROM/268/37.DAT` | 157520 to 286176 |
| 58425–58471 (47 files) | `ROM/192/2.DAT` to `ROM/268/38.DAT` | 161488 to 274384 |
| 58809–58855 (47 files) | `ROM/192/78.DAT` to `ROM/268/39.DAT` | 158032 to 289632 |
| 59193–59239 (47 files) | `ROM/193/26.DAT` to `ROM/268/40.DAT` | 162064 to 280512 |
| 59577–59623 (47 files) | `ROM/193/102.DAT` to `ROM/268/41.DAT` | 144272 to 267552 |
| 59961–60007 (47 files) | `ROM/194/50.DAT` to `ROM/268/42.DAT` | 160608 to 299648 |
| 60345–60391 (47 files) | `ROM/195/4.DAT` to `ROM/268/43.DAT` | 162224 to 292880 |
| 60729–61239 (511 files) | `ROM/13/38.DAT` to `ROM/13/38.DAT` | 176 to 829312 |
| 61241–61278 (38 files) | `ROM/189/43.DAT` to `ROM/189/80.DAT` | 256 to 385664 |
| 61280–61288 (9 files) | `ROM/189/82.DAT` to `ROM/189/90.DAT` | 41728 to 345648 |
| 61290–61310 (21 files) | `ROM/189/92.DAT` to `ROM/189/112.DAT` | 106752 to 551600 |
| 61451–61466 (16 files) | `ROM/199/75.DAT` to `ROM/76/29.DAT` | 82160 to 348768 |
| 61473 | `ROM/76/123.DAT` | 160 |
| 61475–61482 (8 files) | `ROM/76/123.DAT` to `ROM/76/123.DAT` | 160 to 160 |
| 61491–61515 (25 files) | `ROM/77/79.DAT` to `ROM/78/119.DAT` | 160 to 442144 |
| 61528–61531 (4 files) | `ROM/78/119.DAT` to `ROM/79/75.DAT` | 160 to 160 |
| 61534–61535 (2 files) | `ROM/79/75.DAT` to `ROM/79/75.DAT` | 160 to 160 |
| 61544–61562 (19 files) | `ROM/79/75.DAT` to `ROM/80/31.DAT` | 160 to 253248 |
| 61567–61568 (2 files) | `ROM/80/116.DAT` to `ROM/80/116.DAT` | 160 to 160 |
| 61572–61578 (7 files) | `ROM/80/116.DAT` to `ROM/80/116.DAT` | 160 to 160 |
| 61583 | `ROM/81/73.DAT` | 160 |
| 61588–61610 (23 files) | `ROM/81/73.DAT` to `ROM/82/30.DAT` | 160 to 280368 |
| 61614–61626 (13 files) | `ROM/82/114.DAT` to `ROM/82/114.DAT` | 160 to 160 |
| 61630–61658 (29 files) | `ROM/83/70.DAT` to `ROM/84/26.DAT` | 160 to 409344 |
| 61664–61667 (4 files) | `ROM/84/110.DAT` to `ROM/84/110.DAT` | 160 to 160 |
| 61669–61674 (6 files) | `ROM/84/110.DAT` to `ROM/84/110.DAT` | 160 to 160 |
| 61680–61683 (4 files) | `ROM/85/66.DAT` to `ROM/85/66.DAT` | 160 to 160 |
| 61685–61706 (22 files) | `ROM/85/66.DAT` to `ROM/86/22.DAT` | 160 to 453232 |
| 61713–61722 (10 files) | `ROM/86/106.DAT` to `ROM/86/106.DAT` | 160 to 160 |
| 61729–61754 (26 files) | `ROM/87/62.DAT` to `ROM/88/18.DAT` | 160 to 415968 |
| 61757 | `ROM/88/102.DAT` | 160 |
| 61760 | `ROM/88/102.DAT` | 160 |
| 61762–61770 (9 files) | `ROM/88/102.DAT` to `ROM/88/102.DAT` | 160 to 160 |
| 61773 | `ROM/88/102.DAT` | 160 |
| 61778–61806 (29 files) | `ROM/89/58.DAT` to `ROM/202/68.DAT` | 160 to 392736 |
| 61817–61846 (30 files) | `ROM/202/79.DAT` to `ROM/202/108.DAT` | 104240 to 556912 |
| 61852–61889 (38 files) | `ROM/202/114.DAT` to `ROM/203/23.DAT` | 121440 to 577120 |
| 61894 | `ROM/203/28.DAT` | 139616 |
| 61897 | `ROM/203/31.DAT` | 147936 |
| 61900 | `ROM/203/34.DAT` | 202928 |
| 61903 | `ROM/203/37.DAT` | 95104 |
| 61911–61940 (30 files) | `ROM/203/45.DAT` to `ROM/203/74.DAT` | 80672 to 423856 |
| 61943–62172 (230 files) | `ROM/203/111.DAT` to `ROM/215/69.DAT` | 38624 to 460368 |
| 62181–62280 (100 files) | `ROM/215/78.DAT` to `ROM/218/60.DAT` | 73184 to 488016 |
| 62297–62303 (7 files) | `ROM/218/77.DAT` to `ROM/218/83.DAT` | 39040 to 340272 |
| 62308–62315 (8 files) | `ROM6/0/19.DAT` to `ROM6/0/26.DAT` | 221184 to 414768 |
| 62319–62408 (90 files) | `ROM6/0/30.DAT` to `ROM/221/17.DAT` | 3376 to 430304 |
| 62410–62412 (3 files) | `ROM/221/19.DAT` to `ROM/221/21.DAT` | 128432 to 241072 |
| 62420–62611 (192 files) | `ROM/221/29.DAT` to `ROM8/0/57.DAT` | 2032 to 465344 |
| 62616–62619 (4 files) | `ROM/224/84.DAT` to `ROM/224/87.DAT` | 46128 to 414144 |
| 62626–62640 (15 files) | `ROM/224/96.DAT` to `ROM/224/110.DAT` | 82928 to 298288 |
| 62646–62669 (24 files) | `ROM/224/122.DAT` to `ROM/226/28.DAT` | 3968 to 428640 |
| 62672–62699 (28 files) | `ROM/226/41.DAT` to `ROM/226/69.DAT` | 6480 to 630000 |
| 62702–62711 (10 files) | `ROM/226/72.DAT` to `ROM/226/81.DAT` | 156512 to 317728 |
| 62722–62730 (9 files) | `ROM/226/92.DAT` to `ROM/226/100.DAT` | 119616 to 347088 |
| 62732–62741 (10 files) | `ROM/226/102.DAT` to `ROM/226/111.DAT` | 266592 to 550720 |
| 62747–62753 (7 files) | `ROM/230/106.DAT` to `ROM/230/112.DAT` | 18320 to 343136 |
| 62757–62786 (30 files) | `ROM/230/116.DAT` to `ROM/231/17.DAT` | 50528 to 522512 |
| 62846–62848 (3 files) | `ROM/267/80.DAT` to `ROM/267/82.DAT` | 75712 to 100448 |
| 62870–62872 (3 files) | `ROM/245/45.DAT` to `ROM/245/47.DAT` | 83648 to 100912 |
| 62904 | `ROM/267/29.DAT` | 114304 |
| 62926–62927 (2 files) | `ROM/327/120.DAT` to `ROM/327/121.DAT` | 50320 to 64960 |
| 62932–62933 (2 files) | `ROM/332/54.DAT` to `ROM/332/55.DAT` | 62656 to 208672 |
| 63387–63450 (64 files) | `ROM/229/100.DAT` to `ROM/28/8.DAT` | 54384 to 132416 |
| 63643–63770 (128 files) | `ROM/247/26.DAT` to `ROM/307/122.DAT` | 10304 to 75968 |
| 63835–63898 (64 files) | `ROM/229/110.DAT` to `ROM/32/112.DAT` | 53136 to 125344 |
| 64091–64218 (128 files) | `ROM/247/28.DAT` to `ROM/308/3.DAT` | 10304 to 75968 |
| 64283–64346 (64 files) | `ROM/229/120.DAT` to `ROM/37/84.DAT` | 54544 to 133792 |
| 64539–64666 (128 files) | `ROM/247/30.DAT` to `ROM/308/12.DAT` | 10304 to 75968 |
| 64731–64794 (64 files) | `ROM/230/2.DAT` to `ROM/42/57.DAT` | 53552 to 126656 |
| 64987–65114 (128 files) | `ROM/247/32.DAT` to `ROM/308/21.DAT` | 10304 to 75968 |
| 65179–65242 (64 files) | `ROM/230/12.DAT` to `ROM/307/54.DAT` | 35952 to 87104 |
| 65435–65562 (128 files) | `ROM/247/34.DAT` to `ROM/308/30.DAT` | 10304 to 75968 |
| 65627–65690 (64 files) | `ROM/230/83.DAT` to `ROM/52/14.DAT` | 53616 to 132448 |
| 65883–66010 (128 files) | `ROM/247/36.DAT` to `ROM/308/39.DAT` | 10304 to 75968 |
| 66075–66119 (45 files) | `ROM/230/22.DAT` to `ROM/266/38.DAT` | 64512 to 107888 |
| 66121–66138 (18 files) | `ROM/266/40.DAT` to `ROM/56/112.DAT` | 57264 to 138464 |
| 66331–66458 (128 files) | `ROM/247/38.DAT` to `ROM/308/48.DAT` | 10304 to 75968 |
| 66460 | `ROM/247/40.DAT` | 13328 |
| 66462 | `ROM/242/53.DAT` | 16976 |
| 66464–66466 (3 files) | `ROM/246/32.DAT` to `ROM/246/34.DAT` | 12160 to 23232 |
| 66469 | `ROM/246/35.DAT` | 11344 |
| 66471 | `ROM/246/36.DAT` | 14832 |
| 66474–66475 (2 files) | `ROM/262/10.DAT` to `ROM/263/105.DAT` | 10752 to 17424 |
| 66478–66483 (6 files) | `ROM/264/119.DAT` to `ROM/266/81.DAT` | 12304 to 39680 |
| 66485–66488 (4 files) | `ROM/266/104.DAT` to `ROM/269/50.DAT` | 21136 to 33296 |
| 66491–66492 (2 files) | `ROM/273/49.DAT` to `ROM/273/50.DAT` | 27696 to 31376 |
| 66494 | `ROM/273/51.DAT` | 23952 |
| 66498 | `ROM/273/52.DAT` | 23760 |
| 66500 | `ROM/273/53.DAT` | 28080 |
| 66503 | `ROM/273/54.DAT` | 27936 |
| 66505–66507 (3 files) | `ROM/273/55.DAT` to `ROM/273/57.DAT` | 28096 to 33280 |
| 66509–66510 (2 files) | `ROM/273/58.DAT` to `ROM/273/59.DAT` | 28352 to 31200 |
| 66512 | `ROM/273/60.DAT` | 25280 |
| 66515–66516 (2 files) | `ROM/273/61.DAT` to `ROM/273/62.DAT` | 29712 to 32416 |
| 66518–66519 (2 files) | `ROM/273/63.DAT` to `ROM/273/64.DAT` | 32480 to 34016 |
| 66521 | `ROM/273/65.DAT` | 31776 |
| 66525 | `ROM/273/66.DAT` | 26384 |
| 66527 | `ROM/273/67.DAT` | 30032 |
| 66529 | `ROM/279/72.DAT` | 18128 |
| 66531–66532 (2 files) | `ROM/279/73.DAT` to `ROM/279/74.DAT` | 23600 to 24256 |
| 66534 | `ROM/279/75.DAT` | 24064 |
| 66536 | `ROM/279/76.DAT` | 26224 |
| 66538–66542 (5 files) | `ROM/279/116.DAT` to `ROM/280/66.DAT` | 21968 to 36656 |
| 66544 | `ROM/281/55.DAT` | 15152 |
| 66546–66547 (2 files) | `ROM/281/56.DAT` to `ROM/281/57.DAT` | 14128 to 15296 |
| 66552–66554 (3 files) | `ROM/288/29.DAT` to `ROM/290/4.DAT` | 12272 to 21472 |
| 66556 | `ROM/290/5.DAT` | 21328 |
| 66558 | `ROM/290/6.DAT` | 14784 |
| 66560 | `ROM/304/73.DAT` | 11728 |
| 66562–66564 (3 files) | `ROM/292/1.DAT` to `ROM/292/3.DAT` | 12768 to 20736 |
| 66568 | `ROM/304/74.DAT` | 18576 |
| 66574–66576 (3 files) | `ROM/304/75.DAT` to `ROM/308/50.DAT` | 14240 to 21472 |
| 66578 | `ROM/308/51.DAT` | 21248 |
| 66580 | `ROM/308/52.DAT` | 14784 |
| 66582–66584 (3 files) | `ROM/313/103.DAT` to `ROM/313/104.DAT` | 22912 to 22912 |
| 66588 | `ROM/247/41.DAT` | 13328 |
| 66590 | `ROM/242/54.DAT` | 16976 |
| 66592–66594 (3 files) | `ROM/246/37.DAT` to `ROM/246/39.DAT` | 12160 to 23232 |
| 66597 | `ROM/246/40.DAT` | 11344 |
| 66599 | `ROM/246/41.DAT` | 14832 |
| 66602–66603 (2 files) | `ROM/262/11.DAT` to `ROM/263/106.DAT` | 10752 to 17424 |
| 66606–66611 (6 files) | `ROM/264/122.DAT` to `ROM/266/82.DAT` | 12304 to 39680 |
| 66613–66616 (4 files) | `ROM/266/105.DAT` to `ROM/269/51.DAT` | 21136 to 33296 |
| 66619–66620 (2 files) | `ROM/276/16.DAT` to `ROM/276/17.DAT` | 27696 to 31376 |
| 66622 | `ROM/276/18.DAT` | 23952 |
| 66626 | `ROM/276/19.DAT` | 23760 |
| 66628 | `ROM/276/20.DAT` | 28080 |
| 66631 | `ROM/276/21.DAT` | 27936 |
| 66633–66635 (3 files) | `ROM/276/22.DAT` to `ROM/276/24.DAT` | 28096 to 33280 |
| 66637–66638 (2 files) | `ROM/276/25.DAT` to `ROM/276/26.DAT` | 28352 to 31200 |
| 66640 | `ROM/276/27.DAT` | 25280 |
| 66643–66644 (2 files) | `ROM/276/28.DAT` to `ROM/276/29.DAT` | 29712 to 32416 |
| 66646–66647 (2 files) | `ROM/276/30.DAT` to `ROM/276/31.DAT` | 32480 to 34016 |
| 66649 | `ROM/276/32.DAT` | 31776 |
| 66653 | `ROM/276/33.DAT` | 26384 |
| 66655 | `ROM/276/34.DAT` | 30032 |
| 66657 | `ROM/279/77.DAT` | 18128 |
| 66659–66660 (2 files) | `ROM/279/78.DAT` to `ROM/279/79.DAT` | 23600 to 24256 |
| 66662 | `ROM/279/80.DAT` | 24064 |
| 66664 | `ROM/279/81.DAT` | 26224 |
| 66666–66670 (5 files) | `ROM/279/117.DAT` to `ROM/280/67.DAT` | 21968 to 36656 |
| 66672 | `ROM/281/58.DAT` | 15152 |
| 66674–66675 (2 files) | `ROM/281/59.DAT` to `ROM/281/60.DAT` | 14128 to 15296 |
| 66680–66682 (3 files) | `ROM/288/30.DAT` to `ROM/290/8.DAT` | 12272 to 21472 |
| 66684 | `ROM/290/9.DAT` | 21328 |
| 66686 | `ROM/290/10.DAT` | 14784 |
| 66688 | `ROM/304/76.DAT` | 11728 |
| 66690–66692 (3 files) | `ROM/292/4.DAT` to `ROM/292/6.DAT` | 12768 to 20736 |
| 66696 | `ROM/304/77.DAT` | 18576 |
| 66702–66704 (3 files) | `ROM/304/78.DAT` to `ROM/308/54.DAT` | 14240 to 21472 |
| 66706 | `ROM/308/55.DAT` | 21248 |
| 66708 | `ROM/308/56.DAT` | 14784 |
| 66710–66712 (3 files) | `ROM/313/105.DAT` to `ROM/313/106.DAT` | 22912 to 22912 |
| 66716 | `ROM/247/42.DAT` | 13328 |
| 66718 | `ROM/242/55.DAT` | 16976 |
| 66720–66722 (3 files) | `ROM/246/42.DAT` to `ROM/246/44.DAT` | 12160 to 23232 |
| 66725 | `ROM/246/45.DAT` | 11344 |
| 66727 | `ROM/246/46.DAT` | 14832 |
| 66730–66731 (2 files) | `ROM/262/12.DAT` to `ROM/263/107.DAT` | 10752 to 17424 |
| 66734–66739 (6 files) | `ROM/264/125.DAT` to `ROM/266/83.DAT` | 12304 to 39680 |
| 66741–66744 (4 files) | `ROM/266/106.DAT` to `ROM/269/52.DAT` | 21136 to 33296 |
| 66747–66748 (2 files) | `ROM/276/35.DAT` to `ROM/276/36.DAT` | 27696 to 31376 |
| 66750 | `ROM/276/37.DAT` | 23952 |
| 66754 | `ROM/276/38.DAT` | 23760 |
| 66756 | `ROM/276/39.DAT` | 28080 |
| 66759 | `ROM/276/40.DAT` | 27936 |
| 66761–66763 (3 files) | `ROM/276/41.DAT` to `ROM/276/43.DAT` | 28096 to 33280 |
| 66765–66766 (2 files) | `ROM/276/44.DAT` to `ROM/276/45.DAT` | 28352 to 31200 |
| 66768 | `ROM/276/46.DAT` | 25280 |
| 66771–66772 (2 files) | `ROM/276/47.DAT` to `ROM/276/48.DAT` | 29712 to 32416 |
| 66774–66775 (2 files) | `ROM/276/49.DAT` to `ROM/276/50.DAT` | 32480 to 34016 |
| 66777 | `ROM/276/51.DAT` | 31776 |
| 66781 | `ROM/276/52.DAT` | 26384 |
| 66783 | `ROM/276/53.DAT` | 30032 |
| 66785 | `ROM/279/82.DAT` | 18128 |
| 66787–66788 (2 files) | `ROM/279/83.DAT` to `ROM/279/84.DAT` | 23600 to 24256 |
| 66790 | `ROM/279/85.DAT` | 24064 |
| 66792 | `ROM/279/86.DAT` | 26224 |
| 66794–66798 (5 files) | `ROM/279/118.DAT` to `ROM/280/68.DAT` | 21968 to 36656 |
| 66800 | `ROM/281/61.DAT` | 15152 |
| 66802–66803 (2 files) | `ROM/281/62.DAT` to `ROM/281/63.DAT` | 14128 to 15296 |
| 66808–66810 (3 files) | `ROM/288/31.DAT` to `ROM/290/12.DAT` | 12272 to 21472 |
| 66812 | `ROM/290/13.DAT` | 21328 |
| 66814 | `ROM/290/14.DAT` | 14784 |
| 66816 | `ROM/304/79.DAT` | 11728 |
| 66818–66820 (3 files) | `ROM/292/7.DAT` to `ROM/292/9.DAT` | 12768 to 20736 |
| 66824 | `ROM/304/80.DAT` | 18576 |
| 66830–66832 (3 files) | `ROM/304/81.DAT` to `ROM/308/58.DAT` | 14240 to 21472 |
| 66834 | `ROM/308/59.DAT` | 21248 |
| 66836 | `ROM/308/60.DAT` | 14784 |
| 66838–66840 (3 files) | `ROM/313/107.DAT` to `ROM/313/108.DAT` | 22912 to 22912 |
| 66844 | `ROM/247/43.DAT` | 13328 |
| 66846 | `ROM/242/56.DAT` | 16976 |
| 66848–66850 (3 files) | `ROM/246/47.DAT` to `ROM/246/49.DAT` | 12160 to 23232 |
| 66853 | `ROM/246/50.DAT` | 11344 |
| 66855 | `ROM/246/51.DAT` | 14832 |
| 66858–66859 (2 files) | `ROM/262/13.DAT` to `ROM/263/108.DAT` | 10752 to 17424 |
| 66862–66867 (6 files) | `ROM/265/0.DAT` to `ROM/266/84.DAT` | 12304 to 39680 |
| 66869–66872 (4 files) | `ROM/266/107.DAT` to `ROM/269/53.DAT` | 21136 to 33296 |
| 66875–66876 (2 files) | `ROM/276/54.DAT` to `ROM/276/55.DAT` | 27696 to 31376 |
| 66878 | `ROM/276/56.DAT` | 23952 |
| 66882 | `ROM/276/57.DAT` | 23760 |
| 66884 | `ROM/276/58.DAT` | 28080 |
| 66887 | `ROM/276/59.DAT` | 27936 |
| 66889–66891 (3 files) | `ROM/276/60.DAT` to `ROM/276/62.DAT` | 28096 to 33280 |
| 66893–66894 (2 files) | `ROM/276/63.DAT` to `ROM/276/64.DAT` | 28352 to 31200 |
| 66896 | `ROM/276/65.DAT` | 25280 |
| 66899–66900 (2 files) | `ROM/276/66.DAT` to `ROM/276/67.DAT` | 29712 to 32416 |
| 66902–66903 (2 files) | `ROM/276/68.DAT` to `ROM/276/69.DAT` | 32480 to 34016 |
| 66905 | `ROM/276/70.DAT` | 31776 |
| 66909 | `ROM/276/71.DAT` | 26384 |
| 66911 | `ROM/276/72.DAT` | 30032 |
| 66913 | `ROM/279/87.DAT` | 18128 |
| 66915–66916 (2 files) | `ROM/279/88.DAT` to `ROM/279/89.DAT` | 23600 to 24256 |
| 66918 | `ROM/279/90.DAT` | 24064 |
| 66920 | `ROM/279/91.DAT` | 26224 |
| 66922–66926 (5 files) | `ROM/279/119.DAT` to `ROM/280/69.DAT` | 21968 to 36656 |
| 66928 | `ROM/281/64.DAT` | 15152 |
| 66930–66931 (2 files) | `ROM/281/65.DAT` to `ROM/281/66.DAT` | 14128 to 15296 |
| 66936–66938 (3 files) | `ROM/288/32.DAT` to `ROM/290/16.DAT` | 12272 to 21472 |
| 66940 | `ROM/290/17.DAT` | 21328 |
| 66942 | `ROM/290/18.DAT` | 14784 |
| 66944 | `ROM/304/82.DAT` | 11728 |
| 66946–66948 (3 files) | `ROM/292/10.DAT` to `ROM/292/12.DAT` | 12768 to 20736 |
| 66952 | `ROM/304/83.DAT` | 18576 |
| 66958–66960 (3 files) | `ROM/304/84.DAT` to `ROM/308/62.DAT` | 14240 to 21472 |
| 66962 | `ROM/308/63.DAT` | 21248 |
| 66964 | `ROM/308/64.DAT` | 14784 |
| 66966–66968 (3 files) | `ROM/313/109.DAT` to `ROM/313/110.DAT` | 22912 to 22912 |
| 66972 | `ROM/247/44.DAT` | 13328 |
| 66974 | `ROM/242/57.DAT` | 16976 |
| 66976–66978 (3 files) | `ROM/246/52.DAT` to `ROM/246/54.DAT` | 12160 to 23232 |
| 66981 | `ROM/246/55.DAT` | 11344 |
| 66983 | `ROM/246/56.DAT` | 14832 |
| 66986–66987 (2 files) | `ROM/262/14.DAT` to `ROM/263/109.DAT` | 10752 to 17424 |
| 66990–66995 (6 files) | `ROM/265/3.DAT` to `ROM/266/85.DAT` | 12304 to 39680 |
| 66997–67000 (4 files) | `ROM/266/108.DAT` to `ROM/269/54.DAT` | 21136 to 33296 |
| 67003–67004 (2 files) | `ROM/276/73.DAT` to `ROM/276/74.DAT` | 27696 to 31376 |
| 67006 | `ROM/276/75.DAT` | 23952 |
| 67010 | `ROM/276/76.DAT` | 23760 |
| 67012 | `ROM/276/77.DAT` | 28080 |
| 67015 | `ROM/276/78.DAT` | 27936 |
| 67017–67019 (3 files) | `ROM/276/79.DAT` to `ROM/276/81.DAT` | 28096 to 33280 |
| 67021–67022 (2 files) | `ROM/276/82.DAT` to `ROM/276/83.DAT` | 28352 to 31200 |
| 67024 | `ROM/276/84.DAT` | 25280 |
| 67027–67028 (2 files) | `ROM/276/85.DAT` to `ROM/276/86.DAT` | 29712 to 32416 |
| 67030–67031 (2 files) | `ROM/276/87.DAT` to `ROM/276/88.DAT` | 32480 to 34016 |
| 67033 | `ROM/276/89.DAT` | 31776 |
| 67037 | `ROM/276/90.DAT` | 26384 |
| 67039 | `ROM/276/91.DAT` | 30032 |
| 67041 | `ROM/279/92.DAT` | 18128 |
| 67043–67044 (2 files) | `ROM/279/93.DAT` to `ROM/279/94.DAT` | 23600 to 24256 |
| 67046 | `ROM/279/95.DAT` | 24064 |
| 67048 | `ROM/279/96.DAT` | 26224 |
| 67050–67054 (5 files) | `ROM/279/120.DAT` to `ROM/280/70.DAT` | 21968 to 36656 |
| 67056 | `ROM/281/67.DAT` | 15152 |
| 67058–67059 (2 files) | `ROM/281/68.DAT` to `ROM/281/69.DAT` | 14128 to 15296 |
| 67064–67066 (3 files) | `ROM/288/33.DAT` to `ROM/290/20.DAT` | 12272 to 21472 |
| 67068 | `ROM/290/21.DAT` | 21328 |
| 67070 | `ROM/290/22.DAT` | 14784 |
| 67072 | `ROM/304/85.DAT` | 11728 |
| 67074–67076 (3 files) | `ROM/292/13.DAT` to `ROM/292/15.DAT` | 12768 to 20736 |
| 67080 | `ROM/304/86.DAT` | 18576 |
| 67086–67088 (3 files) | `ROM/304/87.DAT` to `ROM/308/66.DAT` | 14240 to 21472 |
| 67090 | `ROM/308/67.DAT` | 21248 |
| 67092 | `ROM/308/68.DAT` | 14784 |
| 67094–67096 (3 files) | `ROM/313/111.DAT` to `ROM/313/112.DAT` | 22912 to 22912 |
| 67100 | `ROM/247/45.DAT` | 13328 |
| 67102 | `ROM/242/58.DAT` | 16976 |
| 67104–67106 (3 files) | `ROM/246/57.DAT` to `ROM/246/59.DAT` | 12160 to 23232 |
| 67109 | `ROM/246/60.DAT` | 11344 |
| 67111 | `ROM/246/61.DAT` | 14832 |
| 67114–67115 (2 files) | `ROM/262/15.DAT` to `ROM/263/110.DAT` | 10752 to 17424 |
| 67118–67123 (6 files) | `ROM/265/6.DAT` to `ROM/266/86.DAT` | 12304 to 39680 |
| 67125–67128 (4 files) | `ROM/266/109.DAT` to `ROM/269/55.DAT` | 21136 to 33296 |
| 67131–67132 (2 files) | `ROM/276/92.DAT` to `ROM/276/93.DAT` | 27696 to 31376 |
| 67134 | `ROM/276/94.DAT` | 23952 |
| 67138 | `ROM/276/95.DAT` | 23760 |
| 67140 | `ROM/276/96.DAT` | 28080 |
| 67143 | `ROM/276/97.DAT` | 27936 |
| 67145–67147 (3 files) | `ROM/276/98.DAT` to `ROM/276/100.DAT` | 28096 to 33280 |
| 67149–67150 (2 files) | `ROM/276/101.DAT` to `ROM/276/102.DAT` | 28352 to 31200 |
| 67152 | `ROM/276/103.DAT` | 25280 |
| 67155–67156 (2 files) | `ROM/276/104.DAT` to `ROM/276/105.DAT` | 29712 to 32416 |
| 67158–67159 (2 files) | `ROM/276/106.DAT` to `ROM/276/107.DAT` | 32480 to 34016 |
| 67161 | `ROM/276/108.DAT` | 31776 |
| 67165 | `ROM/276/109.DAT` | 26384 |
| 67167 | `ROM/276/110.DAT` | 30032 |
| 67169 | `ROM/279/97.DAT` | 18128 |
| 67171–67172 (2 files) | `ROM/279/98.DAT` to `ROM/279/99.DAT` | 23600 to 24256 |
| 67174 | `ROM/279/100.DAT` | 24064 |
| 67176 | `ROM/279/101.DAT` | 26224 |
| 67178–67182 (5 files) | `ROM/279/121.DAT` to `ROM/280/71.DAT` | 21968 to 36656 |
| 67184 | `ROM/281/70.DAT` | 15152 |
| 67186–67187 (2 files) | `ROM/281/71.DAT` to `ROM/281/72.DAT` | 14128 to 15296 |
| 67192–67194 (3 files) | `ROM/288/34.DAT` to `ROM/290/24.DAT` | 12272 to 21472 |
| 67196 | `ROM/290/25.DAT` | 21328 |
| 67198 | `ROM/290/26.DAT` | 14784 |
| 67200 | `ROM/304/88.DAT` | 11728 |
| 67202–67204 (3 files) | `ROM/292/16.DAT` to `ROM/292/18.DAT` | 12768 to 20736 |
| 67208 | `ROM/304/89.DAT` | 18576 |
| 67214–67216 (3 files) | `ROM/304/90.DAT` to `ROM/308/70.DAT` | 14240 to 21472 |
| 67218 | `ROM/308/71.DAT` | 21248 |
| 67220 | `ROM/308/72.DAT` | 14784 |
| 67222–67224 (3 files) | `ROM/313/113.DAT` to `ROM/313/114.DAT` | 22912 to 22912 |
| 67228 | `ROM/247/46.DAT` | 13328 |
| 67230 | `ROM/242/59.DAT` | 16976 |
| 67232–67234 (3 files) | `ROM/246/62.DAT` to `ROM/246/64.DAT` | 12160 to 23232 |
| 67237 | `ROM/246/65.DAT` | 11344 |
| 67239 | `ROM/246/66.DAT` | 14832 |
| 67242–67243 (2 files) | `ROM/262/16.DAT` to `ROM/263/111.DAT` | 10752 to 17424 |
| 67246–67251 (6 files) | `ROM/265/9.DAT` to `ROM/266/87.DAT` | 12304 to 39680 |
| 67253–67256 (4 files) | `ROM/266/110.DAT` to `ROM/269/56.DAT` | 21136 to 33296 |
| 67259–67260 (2 files) | `ROM/276/111.DAT` to `ROM/276/112.DAT` | 27696 to 31376 |
| 67262 | `ROM/276/113.DAT` | 23952 |
| 67266 | `ROM/276/114.DAT` | 23760 |
| 67268 | `ROM/276/115.DAT` | 28080 |
| 67271 | `ROM/276/116.DAT` | 27936 |
| 67273–67275 (3 files) | `ROM/276/117.DAT` to `ROM/276/119.DAT` | 28096 to 33280 |
| 67277–67278 (2 files) | `ROM/276/120.DAT` to `ROM/276/121.DAT` | 28352 to 31200 |
| 67280 | `ROM/276/122.DAT` | 25280 |
| 67283–67284 (2 files) | `ROM/276/123.DAT` to `ROM/276/124.DAT` | 29712 to 32416 |
| 67286–67287 (2 files) | `ROM/276/125.DAT` to `ROM/276/126.DAT` | 32480 to 34016 |
| 67289 | `ROM/276/127.DAT` | 31776 |
| 67293 | `ROM/277/0.DAT` | 26384 |
| 67295 | `ROM/277/1.DAT` | 30032 |
| 67297 | `ROM/279/102.DAT` | 18128 |
| 67299–67300 (2 files) | `ROM/279/103.DAT` to `ROM/279/104.DAT` | 23600 to 24256 |
| 67302 | `ROM/279/105.DAT` | 24064 |
| 67304 | `ROM/279/106.DAT` | 26224 |
| 67306–67310 (5 files) | `ROM/279/122.DAT` to `ROM/280/72.DAT` | 21968 to 36656 |
| 67312 | `ROM/281/73.DAT` | 15152 |
| 67314–67315 (2 files) | `ROM/281/74.DAT` to `ROM/281/75.DAT` | 14128 to 15296 |
| 67320–67322 (3 files) | `ROM/288/35.DAT` to `ROM/290/28.DAT` | 12272 to 21472 |
| 67324 | `ROM/290/29.DAT` | 21328 |
| 67326 | `ROM/290/30.DAT` | 14784 |
| 67328 | `ROM/304/91.DAT` | 11728 |
| 67330–67332 (3 files) | `ROM/292/19.DAT` to `ROM/292/21.DAT` | 12768 to 20736 |
| 67336 | `ROM/304/92.DAT` | 18576 |
| 67342–67344 (3 files) | `ROM/304/93.DAT` to `ROM/308/74.DAT` | 14240 to 21472 |
| 67346 | `ROM/308/75.DAT` | 21248 |
| 67348 | `ROM/308/76.DAT` | 14784 |
| 67350–67352 (3 files) | `ROM/313/115.DAT` to `ROM/313/116.DAT` | 22912 to 22912 |
| 67355–67545 (191 files) | `ROM/10/9.DAT` to `ROM8/0/34.DAT` | 400 to 1175568 |
| 67547–67610 (64 files) | `ROM8/0/36.DAT` to `ROM/239/63.DAT` | 5952 to 1118496 |
| 69411–69425 (15 files) | `ROM/231/38.DAT` to `ROM/238/79.DAT` | 56224 to 637136 |
| 69430–69455 (26 files) | `ROM/239/23.DAT` to `ROM/240/89.DAT` | 73200 to 711616 |
| 69460–69463 (4 files) | `ROM/240/94.DAT` to `ROM/240/97.DAT` | 210800 to 316064 |
| 69470–69473 (4 files) | `ROM/241/74.DAT` to `ROM/241/77.DAT` | 87056 to 302912 |
| 69480–69481 (2 files) | `ROM/246/77.DAT` to `ROM/246/78.DAT` | 125536 to 269424 |
| 69484–69487 (4 files) | `ROM/246/81.DAT` to `ROM/246/84.DAT` | 133904 to 248928 |
| 69489 | `ROM/246/86.DAT` | 27936 |
| 69494–69506 (13 files) | `ROM/246/91.DAT` to `ROM/247/49.DAT` | 53744 to 469776 |
| 69514–69515 (2 files) | `ROM/249/45.DAT` to `ROM/249/46.DAT` | 103056 to 119968 |
| 69517–69538 (22 files) | `ROM/250/8.DAT` to `ROM/254/71.DAT` | 148208 to 492160 |
| 69540–69597 (58 files) | `ROM/334/8.DAT` to `ROM/300/96.DAT` | 640 to 543648 |
| 69600–69602 (3 files) | `ROM/293/26.DAT` to `ROM/293/28.DAT` | 41344 to 362064 |
| 69605–69675 (71 files) | `ROM/293/31.DAT` to `ROM/302/116.DAT` | 576 to 521200 |
| 69677–69678 (2 files) | `ROM/302/123.DAT` to `ROM/302/124.DAT` | 290224 to 302928 |
| 69682–69704 (23 files) | `ROM/306/89.DAT` to `ROM/306/111.DAT` | 184336 to 411024 |
| 69709–69783 (75 files) | `ROM/307/0.DAT` to `ROM/311/56.DAT` | 576 to 780832 |
| 69789–69809 (21 files) | `ROM/311/77.DAT` to `ROM/311/97.DAT` | 111120 to 624736 |
| 69814–69913 (100 files) | `ROM/313/38.DAT` to `ROM/316/78.DAT` | 416 to 598784 |
| 69918–69946 (29 files) | `ROM/318/0.DAT` to `ROM/318/74.DAT` | 253392 to 600176 |
| 69948–69967 (20 files) | `ROM/318/76.DAT` to `ROM/318/95.DAT` | 111824 to 480160 |
| 69972–70005 (34 files) | `ROM/320/35.DAT` to `ROM/321/0.DAT` | 22352 to 667952 |
| 70007–70036 (30 files) | `ROM/321/2.DAT` to `ROM/321/31.DAT` | 146656 to 573536 |
| 70038–70040 (3 files) | `ROM/321/33.DAT` to `ROM/321/35.DAT` | 26912 to 480448 |
| 70043–70125 (83 files) | `ROM/321/38.DAT` to `ROM/322/71.DAT` | 32016 to 681904 |
| 70131–70150 (20 files) | `ROM/322/77.DAT` to `ROM/322/96.DAT` | 155312 to 464432 |
| 70153–70156 (4 files) | `ROM/322/99.DAT` to `ROM/322/102.DAT` | 184976 to 471936 |
| 70163–70179 (17 files) | `ROM/323/16.DAT` to `ROM/323/32.DAT` | 195360 to 475408 |
| 70183–70193 (11 files) | `ROM/323/37.DAT` to `ROM/326/58.DAT` | 19136 to 585472 |
| 70197–70299 (103 files) | `ROM/332/56.DAT` to `ROM/342/16.DAT` | 22336 to 729696 |
| 70304–70309 (6 files) | `ROM/343/21.DAT` to `ROM/343/26.DAT` | 246272 to 456496 |
| 70314–70322 (9 files) | `ROM/346/0.DAT` to `ROM/346/8.DAT` | 7504 to 866096 |
| 70324–70325 (2 files) | `ROM/349/15.DAT` to `ROM/349/16.DAT` | 171440 to 326000 |
| 70329 | `ROM/352/22.DAT` | 192928 |
| 70435–70450 (16 files) | `ROM/10/9.DAT` to `ROM/239/103.DAT` | 8624 to 450864 |
| 70452–70453 (2 files) | `ROM/239/105.DAT` to `ROM/239/106.DAT` | 223648 to 223904 |
| 70455–70468 (14 files) | `ROM/239/108.DAT` to `ROM/239/121.DAT` | 27408 to 396400 |
| 70470–70864 (395 files) | `ROM/239/123.DAT` to `ROM/348/123.DAT` | 304 to 773952 |
| 70866–70933 (68 files) | `ROM/348/125.DAT` to `ROM/350/42.DAT` | 9552 to 736432 |
| 70935–70945 (11 files) | `ROM/350/44.DAT` to `ROM/350/55.DAT` | 37776 to 325040 |
| 70957–71061 (105 files) | `ROM/287/55.DAT` to `ROM/317/91.DAT` | 1776 to 75968 |
| 71067–71168 (102 files) | `ROM/317/97.DAT` to `ROM/352/59.DAT` | 432 to 69776 |
| 71176–71229 (54 files) | `ROM/364/4.DAT` to `ROM/370/45.DAT` | 3168 to 44880 |
| 71231–71246 (16 files) | `ROM/370/47.DAT` to `ROM/370/62.DAT` | 9600 to 49456 |
| 71503–71682 (180 files) | `ROM/268/15.DAT` to `ROM/28/8.DAT` | 53104 to 163664 |
| 71690–71694 (5 files) | `ROM/28/8.DAT` to `ROM/28/8.DAT` | 54384 to 54384 |
| 71696–71707 (12 files) | `ROM/383/63.DAT` to `ROM/28/8.DAT` | 53424 to 59168 |
| 71710–71714 (5 files) | `ROM/28/8.DAT` to `ROM/28/8.DAT` | 54384 to 54384 |
| 71716–71758 (43 files) | `ROM/28/8.DAT` to `ROM/28/8.DAT` | 54384 to 54384 |
| 72527–72665 (139 files) | `ROM/29/24.DAT` to `ROM/349/24.DAT` | 10640 to 74000 |
| 72669–72686 (18 files) | `ROM/354/95.DAT` to `ROM/357/46.DAT` | 14080 to 30240 |
| 72688–72782 (95 files) | `ROM/353/4.DAT` to `ROM/369/81.DAT` | 10000 to 66640 |
| 73039–73218 (180 files) | `ROM/277/66.DAT` to `ROM/32/112.DAT` | 53120 to 160800 |
| 73226–73230 (5 files) | `ROM/32/112.DAT` to `ROM/32/112.DAT` | 53136 to 53136 |
| 73232–73243 (12 files) | `ROM/383/88.DAT` to `ROM/32/112.DAT` | 53136 to 60704 |
| 73246–73250 (5 files) | `ROM/32/112.DAT` to `ROM/32/112.DAT` | 53136 to 53136 |
| 73252–73294 (43 files) | `ROM/32/112.DAT` to `ROM/32/112.DAT` | 53136 to 53136 |
| 74063–74201 (139 files) | `ROM/34/0.DAT` to `ROM/349/26.DAT` | 10640 to 74000 |
| 74205–74222 (18 files) | `ROM/354/96.DAT` to `ROM/357/51.DAT` | 14080 to 30240 |
| 74224–74318 (95 files) | `ROM/353/5.DAT` to `ROM/369/91.DAT` | 10000 to 66640 |
| 74575–74754 (180 files) | `ROM/277/92.DAT` to `ROM/37/84.DAT` | 54544 to 165520 |
| 74762–74766 (5 files) | `ROM/37/84.DAT` to `ROM/37/84.DAT` | 55312 to 55312 |
| 74768–74779 (12 files) | `ROM/383/113.DAT` to `ROM/37/84.DAT` | 55312 to 62800 |
| 74782–74786 (5 files) | `ROM/37/84.DAT` to `ROM/37/84.DAT` | 55312 to 55312 |
| 74788–74830 (43 files) | `ROM/37/84.DAT` to `ROM/37/84.DAT` | 55312 to 55312 |
| 75599–75737 (139 files) | `ROM/38/96.DAT` to `ROM/349/28.DAT` | 10640 to 74000 |
| 75741–75758 (18 files) | `ROM/354/97.DAT` to `ROM/357/56.DAT` | 14080 to 30240 |
| 75760–75854 (95 files) | `ROM/353/6.DAT` to `ROM/369/101.DAT` | 10000 to 66640 |
| 76111–76290 (180 files) | `ROM/277/118.DAT` to `ROM/42/57.DAT` | 53216 to 163200 |
| 76298–76302 (5 files) | `ROM/42/57.DAT` to `ROM/42/57.DAT` | 53552 to 53552 |
| 76304–76315 (12 files) | `ROM/384/10.DAT` to `ROM/42/57.DAT` | 53552 to 61712 |
| 76318–76322 (5 files) | `ROM/42/57.DAT` to `ROM/42/57.DAT` | 53552 to 53552 |
| 76324–76366 (43 files) | `ROM/42/57.DAT` to `ROM/42/57.DAT` | 53552 to 53552 |
| 77135–77273 (139 files) | `ROM/43/69.DAT` to `ROM/349/30.DAT` | 10640 to 74000 |
| 77277–77294 (18 files) | `ROM/354/98.DAT` to `ROM/357/61.DAT` | 14080 to 30240 |
| 77296–77390 (95 files) | `ROM/353/7.DAT` to `ROM/369/111.DAT` | 10000 to 66640 |
| 77647–77826 (180 files) | `ROM/278/16.DAT` to `ROM/47/18.DAT` | 33984 to 130176 |
| 77834–77838 (5 files) | `ROM/47/18.DAT` to `ROM/47/18.DAT` | 33984 to 33984 |
| 77840–77851 (12 files) | `ROM/384/35.DAT` to `ROM/47/18.DAT` | 33984 to 42864 |
| 77854–77858 (5 files) | `ROM/47/18.DAT` to `ROM/47/18.DAT` | 33984 to 33984 |
| 77860–77902 (43 files) | `ROM/47/18.DAT` to `ROM/47/18.DAT` | 33984 to 33984 |
| 78671–78809 (139 files) | `ROM/48/30.DAT` to `ROM/349/32.DAT` | 10640 to 74000 |
| 78813–78830 (18 files) | `ROM/354/99.DAT` to `ROM/357/68.DAT` | 14080 to 30240 |
| 78832–78926 (95 files) | `ROM/353/8.DAT` to `ROM/369/121.DAT` | 10000 to 66640 |
| 79183–79362 (180 files) | `ROM/278/42.DAT` to `ROM/52/14.DAT` | 53584 to 166976 |
| 79370–79374 (5 files) | `ROM/52/14.DAT` to `ROM/52/14.DAT` | 53616 to 53616 |
| 79376–79387 (12 files) | `ROM/384/60.DAT` to `ROM/52/14.DAT` | 53616 to 60256 |
| 79390–79394 (5 files) | `ROM/52/14.DAT` to `ROM/52/14.DAT` | 53616 to 53616 |
| 79396–79438 (43 files) | `ROM/52/14.DAT` to `ROM/52/14.DAT` | 53616 to 53616 |
| 80207–80345 (139 files) | `ROM/53/26.DAT` to `ROM/349/34.DAT` | 10640 to 74000 |
| 80349–80366 (18 files) | `ROM/354/100.DAT` to `ROM/357/73.DAT` | 14080 to 30240 |
| 80368–80462 (95 files) | `ROM/353/9.DAT` to `ROM/370/3.DAT` | 10000 to 66640 |
| 80719–80898 (180 files) | `ROM/278/68.DAT` to `ROM/56/112.DAT` | 55616 to 174032 |
| 80906–80910 (5 files) | `ROM/56/112.DAT` to `ROM/56/112.DAT` | 57264 to 57264 |
| 80912–80923 (12 files) | `ROM/384/85.DAT` to `ROM/56/112.DAT` | 57264 to 63728 |
| 80926–80930 (5 files) | `ROM/56/112.DAT` to `ROM/56/112.DAT` | 57264 to 57264 |
| 80932–80974 (43 files) | `ROM/56/112.DAT` to `ROM/56/112.DAT` | 57264 to 57264 |
| 81743–81881 (139 files) | `ROM/57/124.DAT` to `ROM/349/36.DAT` | 10640 to 74000 |
| 81885–81902 (18 files) | `ROM/354/101.DAT` to `ROM/357/78.DAT` | 14080 to 30240 |
| 81904–81998 (95 files) | `ROM/353/10.DAT` to `ROM/370/13.DAT` | 10000 to 66640 |
| 82035 | `ROM/376/73.DAT` | 40864 |
| 82066–82070 (5 files) | `ROM/317/17.DAT` to `ROM/319/109.DAT` | 11344 to 22576 |
| 82072 | `ROM/319/110.DAT` | 22912 |
| 82076 | `ROM/319/111.DAT` | 12848 |
| 82078 | `ROM/319/112.DAT` | 23632 |
| 82082–82084 (3 files) | `ROM/325/67.DAT` to `ROM/325/69.DAT` | 17136 to 25312 |
| 82086–82088 (3 files) | `ROM/325/70.DAT` to `ROM/327/73.DAT` | 20032 to 22624 |
| 82090–82092 (3 files) | `ROM/327/74.DAT` to `ROM/331/99.DAT` | 14304 to 20816 |
| 82094 | `ROM/331/100.DAT` | 20448 |
| 82098 | `ROM/331/101.DAT` | 12144 |
| 82100 | `ROM/331/102.DAT` | 15136 |
| 82102 | `ROM/331/103.DAT` | 20832 |
| 82105 | `ROM/331/104.DAT` | 18240 |
| 82107–82112 (6 files) | `ROM/331/105.DAT` to `ROM/337/1.DAT` | 15296 to 24800 |
| 82114–82117 (4 files) | `ROM/337/2.DAT` to `ROM/344/123.DAT` | 13536 to 42256 |
| 82119–82120 (2 files) | `ROM/344/124.DAT` to `ROM/344/125.DAT` | 19872 to 26208 |
| 82122 | `ROM/344/126.DAT` | 23520 |
| 82126 | `ROM/344/127.DAT` | 23728 |
| 82128 | `ROM/345/0.DAT` | 27760 |
| 82130 | `ROM/341/93.DAT` | 18480 |
| 82134 | `ROM/380/35.DAT` | 41616 |
| 82141–82144 (4 files) | `ROM/354/102.DAT` to `ROM/362/77.DAT` | 19072 to 26624 |
| 82146 | `ROM/354/1.DAT` | 23792 |
| 82148–82149 (2 files) | `ROM/368/27.DAT` to `ROM/355/19.DAT` | 22752 to 25968 |
| 82152 | `ROM/354/124.DAT` | 20656 |
| 82155 | `ROM/368/28.DAT` | 15632 |
| 82157 | `ROM/352/77.DAT` | 18048 |
| 82160 | `ROM/353/11.DAT` | 11936 |
| 82162–82164 (3 files) | `ROM/363/6.DAT` to `ROM/365/15.DAT` | 10000 to 12832 |
| 82166 | `ROM/355/112.DAT` | 35424 |
| 82170 | `ROM/356/111.DAT` | 20768 |
| 82173 | `ROM/356/112.DAT` | 15568 |
| 82175 | `ROM/356/113.DAT` | 18240 |
| 82177–82178 (2 files) | `ROM/356/114.DAT` to `ROM/356/115.DAT` | 18736 to 19840 |
| 82181–82186 (6 files) | `ROM/380/19.DAT` to `ROM/358/69.DAT` | 10752 to 25440 |
| 82189–82190 (2 files) | `ROM/357/117.DAT` to `ROM/358/111.DAT` | 10784 to 30736 |
| 82193–82196 (4 files) | `ROM/358/11.DAT` to `ROM/359/105.DAT` | 13040 to 30608 |
| 82198 | `ROM/359/106.DAT` | 13904 |
| 82202 | `ROM/359/107.DAT` | 10272 |
| 82204 | `ROM/359/108.DAT` | 11184 |
| 82206–82207 (2 files) | `ROM/360/111.DAT` to `ROM/360/112.DAT` | 24400 to 39680 |
| 82209 | `ROM/360/113.DAT` | 30576 |
| 82213 | `ROM/360/114.DAT` | 26224 |
| 82215 | `ROM/360/115.DAT` | 21968 |
| 82217 | `ROM/361/34.DAT` | 29888 |
| 82219 | `ROM/361/108.DAT` | 20192 |
| 82221 | `ROM/362/78.DAT` | 19424 |
| 82224–82225 (2 files) | `ROM/372/44.DAT` to `ROM/363/43.DAT` | 13680 to 23296 |
| 82232–82233 (2 files) | `ROM/369/16.DAT` to `ROM/368/29.DAT` | 17792 to 30320 |
| 82235–82236 (2 files) | `ROM/368/30.DAT` to `ROM/368/31.DAT` | 11344 to 12768 |
| 82238 | `ROM/368/32.DAT` | 20736 |
| 82241 | `ROM/368/33.DAT` | 18576 |
| 82243 | `ROM/368/34.DAT` | 21440 |
| 82245–82246 (2 files) | `ROM/364/58.DAT` to `ROM/370/81.DAT` | 53856 to 66640 |
| 82250–82252 (3 files) | `ROM/370/14.DAT` to `ROM/370/16.DAT` | 10752 to 14496 |
| 82291 | `ROM/376/75.DAT` | 40864 |
| 82322–82326 (5 files) | `ROM/317/18.DAT` to `ROM/319/115.DAT` | 11344 to 22576 |
| 82328 | `ROM/319/116.DAT` | 22912 |
| 82332 | `ROM/319/117.DAT` | 12848 |
| 82334 | `ROM/319/118.DAT` | 23632 |
| 82338–82340 (3 files) | `ROM/325/71.DAT` to `ROM/325/73.DAT` | 17136 to 25312 |
| 82342–82344 (3 files) | `ROM/325/74.DAT` to `ROM/327/75.DAT` | 20032 to 22624 |
| 82346–82348 (3 files) | `ROM/327/76.DAT` to `ROM/331/109.DAT` | 14304 to 20816 |
| 82350 | `ROM/331/110.DAT` | 20448 |
| 82354 | `ROM/331/111.DAT` | 12144 |
| 82356 | `ROM/331/112.DAT` | 15136 |
| 82358 | `ROM/331/113.DAT` | 20832 |
| 82361 | `ROM/331/114.DAT` | 18240 |
| 82363–82368 (6 files) | `ROM/331/115.DAT` to `ROM/337/6.DAT` | 15296 to 24800 |
| 82370–82373 (4 files) | `ROM/337/7.DAT` to `ROM/345/2.DAT` | 13536 to 42256 |
| 82375–82376 (2 files) | `ROM/345/3.DAT` to `ROM/345/4.DAT` | 19872 to 26208 |
| 82378 | `ROM/345/5.DAT` | 23520 |
| 82382 | `ROM/345/6.DAT` | 23728 |
| 82384 | `ROM/345/7.DAT` | 27760 |
| 82386 | `ROM/341/94.DAT` | 18480 |
| 82390 | `ROM/380/36.DAT` | 54624 |
| 82397–82400 (4 files) | `ROM/354/103.DAT` to `ROM/362/79.DAT` | 19072 to 26624 |
| 82402 | `ROM/354/2.DAT` | 23792 |
| 82404–82405 (2 files) | `ROM/368/36.DAT` to `ROM/355/20.DAT` | 22752 to 25968 |
| 82408 | `ROM/354/125.DAT` | 20656 |
| 82411 | `ROM/368/37.DAT` | 15632 |
| 82413 | `ROM/352/78.DAT` | 17312 |
| 82416 | `ROM/353/12.DAT` | 11936 |
| 82418–82420 (3 files) | `ROM/363/8.DAT` to `ROM/365/16.DAT` | 10000 to 12832 |
| 82422 | `ROM/355/113.DAT` | 35424 |
| 82426 | `ROM/356/116.DAT` | 20768 |
| 82429 | `ROM/356/117.DAT` | 15568 |
| 82431 | `ROM/356/118.DAT` | 18240 |
| 82433–82434 (2 files) | `ROM/356/119.DAT` to `ROM/356/120.DAT` | 18736 to 19840 |
| 82437–82442 (6 files) | `ROM/380/20.DAT` to `ROM/358/72.DAT` | 10752 to 25440 |
| 82445–82446 (2 files) | `ROM/357/118.DAT` to `ROM/358/113.DAT` | 10784 to 30736 |
| 82449–82452 (4 files) | `ROM/358/12.DAT` to `ROM/359/110.DAT` | 13040 to 30608 |
| 82454 | `ROM/359/111.DAT` | 13904 |
| 82458 | `ROM/359/112.DAT` | 10272 |
| 82460 | `ROM/359/113.DAT` | 11184 |
| 82462–82463 (2 files) | `ROM/360/116.DAT` to `ROM/360/117.DAT` | 24400 to 39680 |
| 82465 | `ROM/360/118.DAT` | 30576 |
| 82469 | `ROM/360/119.DAT` | 26224 |
| 82471 | `ROM/360/120.DAT` | 21968 |
| 82473 | `ROM/361/37.DAT` | 29888 |
| 82475 | `ROM/361/109.DAT` | 20192 |
| 82477 | `ROM/362/80.DAT` | 19424 |
| 82480–82481 (2 files) | `ROM/372/45.DAT` to `ROM/363/44.DAT` | 13680 to 23296 |
| 82488–82489 (2 files) | `ROM/369/17.DAT` to `ROM/368/38.DAT` | 17792 to 30320 |
| 82491–82492 (2 files) | `ROM/368/39.DAT` to `ROM/368/40.DAT` | 11344 to 12768 |
| 82494 | `ROM/368/41.DAT` | 20736 |
| 82497 | `ROM/368/42.DAT` | 18576 |
| 82499 | `ROM/368/43.DAT` | 21440 |
| 82501–82502 (2 files) | `ROM/364/59.DAT` to `ROM/370/82.DAT` | 53856 to 66640 |
| 82506–82508 (3 files) | `ROM/370/17.DAT` to `ROM/370/19.DAT` | 10752 to 14496 |
| 82547 | `ROM/376/77.DAT` | 40864 |
| 82578–82582 (5 files) | `ROM/317/19.DAT` to `ROM/319/121.DAT` | 11344 to 22576 |
| 82584 | `ROM/319/122.DAT` | 22912 |
| 82588 | `ROM/319/123.DAT` | 12848 |
| 82590 | `ROM/319/124.DAT` | 23632 |
| 82594–82596 (3 files) | `ROM/325/75.DAT` to `ROM/325/77.DAT` | 17136 to 25312 |
| 82598–82600 (3 files) | `ROM/325/78.DAT` to `ROM/327/77.DAT` | 20032 to 22624 |
| 82602–82604 (3 files) | `ROM/327/78.DAT` to `ROM/331/119.DAT` | 14304 to 20816 |
| 82606 | `ROM/331/120.DAT` | 20448 |
| 82610 | `ROM/331/121.DAT` | 12144 |
| 82612 | `ROM/331/122.DAT` | 15136 |
| 82614 | `ROM/331/123.DAT` | 20832 |
| 82617 | `ROM/331/124.DAT` | 18240 |
| 82619–82624 (6 files) | `ROM/331/125.DAT` to `ROM/337/11.DAT` | 15296 to 24800 |
| 82626–82629 (4 files) | `ROM/337/12.DAT` to `ROM/345/9.DAT` | 13536 to 42256 |
| 82631–82632 (2 files) | `ROM/345/10.DAT` to `ROM/345/11.DAT` | 19872 to 26208 |
| 82634 | `ROM/345/12.DAT` | 23520 |
| 82638 | `ROM/345/13.DAT` | 23728 |
| 82640 | `ROM/345/14.DAT` | 27760 |
| 82642 | `ROM/341/95.DAT` | 18480 |
| 82646 | `ROM/380/37.DAT` | 54624 |
| 82653–82656 (4 files) | `ROM/354/104.DAT` to `ROM/362/81.DAT` | 19072 to 26624 |
| 82658 | `ROM/354/3.DAT` | 23792 |
| 82660–82661 (2 files) | `ROM/368/45.DAT` to `ROM/355/21.DAT` | 22752 to 25968 |
| 82664 | `ROM/354/126.DAT` | 20656 |
| 82667 | `ROM/368/46.DAT` | 15632 |
| 82669 | `ROM/352/79.DAT` | 17312 |
| 82672 | `ROM/353/13.DAT` | 11936 |
| 82674–82676 (3 files) | `ROM/363/10.DAT` to `ROM/365/17.DAT` | 10000 to 12832 |
| 82678 | `ROM/355/114.DAT` | 35424 |
| 82682 | `ROM/356/121.DAT` | 20768 |
| 82685 | `ROM/356/122.DAT` | 15568 |
| 82687 | `ROM/356/123.DAT` | 18240 |
| 82689–82690 (2 files) | `ROM/356/124.DAT` to `ROM/356/125.DAT` | 18736 to 19840 |
| 82693–82698 (6 files) | `ROM/380/21.DAT` to `ROM/358/75.DAT` | 10752 to 25440 |
| 82701–82702 (2 files) | `ROM/357/119.DAT` to `ROM/358/115.DAT` | 10784 to 30736 |
| 82705–82708 (4 files) | `ROM/358/13.DAT` to `ROM/359/115.DAT` | 13040 to 30608 |
| 82710 | `ROM/359/116.DAT` | 13904 |
| 82714 | `ROM/359/117.DAT` | 10272 |
| 82716 | `ROM/359/118.DAT` | 11184 |
| 82718–82719 (2 files) | `ROM/360/121.DAT` to `ROM/360/122.DAT` | 24400 to 39680 |
| 82721 | `ROM/360/123.DAT` | 30576 |
| 82725 | `ROM/360/124.DAT` | 26224 |
| 82727 | `ROM/360/125.DAT` | 21968 |
| 82729 | `ROM/361/40.DAT` | 29888 |
| 82731 | `ROM/361/110.DAT` | 20192 |
| 82733 | `ROM/362/82.DAT` | 18720 |
| 82736–82737 (2 files) | `ROM/372/46.DAT` to `ROM/363/45.DAT` | 13680 to 23296 |
| 82744–82745 (2 files) | `ROM/369/18.DAT` to `ROM/368/47.DAT` | 17792 to 30320 |
| 82747–82748 (2 files) | `ROM/368/48.DAT` to `ROM/368/49.DAT` | 11344 to 12768 |
| 82750 | `ROM/368/50.DAT` | 20736 |
| 82753 | `ROM/368/51.DAT` | 18576 |
| 82755 | `ROM/368/52.DAT` | 21440 |
| 82757–82758 (2 files) | `ROM/364/60.DAT` to `ROM/370/83.DAT` | 53856 to 66640 |
| 82762–82764 (3 files) | `ROM/370/20.DAT` to `ROM/370/22.DAT` | 10752 to 14496 |
| 82803 | `ROM/376/79.DAT` | 40864 |
| 82834–82838 (5 files) | `ROM/317/20.DAT` to `ROM/319/127.DAT` | 11344 to 22576 |
| 82840 | `ROM/320/0.DAT` | 22912 |
| 82844 | `ROM/320/1.DAT` | 12848 |
| 82846 | `ROM/320/2.DAT` | 23632 |
| 82850–82852 (3 files) | `ROM/325/79.DAT` to `ROM/325/81.DAT` | 17136 to 25312 |
| 82854–82856 (3 files) | `ROM/325/82.DAT` to `ROM/327/79.DAT` | 20032 to 22624 |
| 82858–82860 (3 files) | `ROM/327/80.DAT` to `ROM/332/1.DAT` | 14304 to 20816 |
| 82862 | `ROM/332/2.DAT` | 20448 |
| 82866 | `ROM/332/3.DAT` | 12144 |
| 82868 | `ROM/332/4.DAT` | 15136 |
| 82870 | `ROM/332/5.DAT` | 20832 |
| 82873 | `ROM/332/6.DAT` | 18240 |
| 82875–82880 (6 files) | `ROM/332/7.DAT` to `ROM/337/16.DAT` | 15296 to 24800 |
| 82882–82885 (4 files) | `ROM/337/17.DAT` to `ROM/345/16.DAT` | 13536 to 42256 |
| 82887–82888 (2 files) | `ROM/345/17.DAT` to `ROM/345/18.DAT` | 19872 to 26208 |
| 82890 | `ROM/345/19.DAT` | 23520 |
| 82894 | `ROM/345/20.DAT` | 23728 |
| 82896 | `ROM/345/21.DAT` | 27760 |
| 82898 | `ROM/341/96.DAT` | 18480 |
| 82902 | `ROM/380/38.DAT` | 54624 |
| 82909–82912 (4 files) | `ROM/354/105.DAT` to `ROM/362/83.DAT` | 19072 to 26624 |
| 82914 | `ROM/354/4.DAT` | 23792 |
| 82916–82917 (2 files) | `ROM/368/54.DAT` to `ROM/355/22.DAT` | 22752 to 25968 |
| 82920 | `ROM/354/127.DAT` | 20656 |
| 82923 | `ROM/368/55.DAT` | 15632 |
| 82925 | `ROM/352/80.DAT` | 17312 |
| 82928 | `ROM/353/14.DAT` | 11936 |
| 82930–82932 (3 files) | `ROM/363/12.DAT` to `ROM/365/18.DAT` | 10000 to 12832 |
| 82934 | `ROM/355/115.DAT` | 35424 |
| 82938 | `ROM/356/126.DAT` | 20768 |
| 82941 | `ROM/356/127.DAT` | 15568 |
| 82943 | `ROM/357/0.DAT` | 18240 |
| 82945–82946 (2 files) | `ROM/357/1.DAT` to `ROM/357/2.DAT` | 18736 to 19840 |
| 82949–82954 (6 files) | `ROM/380/22.DAT` to `ROM/358/78.DAT` | 10752 to 25440 |
| 82957–82958 (2 files) | `ROM/357/120.DAT` to `ROM/358/117.DAT` | 10784 to 30736 |
| 82961–82964 (4 files) | `ROM/358/14.DAT` to `ROM/359/120.DAT` | 13040 to 30608 |
| 82966 | `ROM/359/121.DAT` | 13904 |
| 82970 | `ROM/359/122.DAT` | 10272 |
| 82972 | `ROM/359/123.DAT` | 11184 |
| 82974–82975 (2 files) | `ROM/360/126.DAT` to `ROM/360/127.DAT` | 24400 to 39680 |
| 82977 | `ROM/361/0.DAT` | 30576 |
| 82981 | `ROM/361/1.DAT` | 26224 |
| 82983 | `ROM/361/2.DAT` | 21968 |
| 82985 | `ROM/361/43.DAT` | 29888 |
| 82987 | `ROM/361/111.DAT` | 20192 |
| 82989 | `ROM/362/84.DAT` | 18720 |
| 82992–82993 (2 files) | `ROM/372/47.DAT` to `ROM/363/46.DAT` | 13680 to 23296 |
| 83000–83001 (2 files) | `ROM/369/19.DAT` to `ROM/368/56.DAT` | 17792 to 30320 |
| 83003–83004 (2 files) | `ROM/368/57.DAT` to `ROM/368/58.DAT` | 11344 to 12768 |
| 83006 | `ROM/368/59.DAT` | 20736 |
| 83009 | `ROM/368/60.DAT` | 18576 |
| 83011 | `ROM/368/61.DAT` | 21440 |
| 83013–83014 (2 files) | `ROM/364/61.DAT` to `ROM/370/84.DAT` | 53856 to 66640 |
| 83018–83020 (3 files) | `ROM/370/23.DAT` to `ROM/370/25.DAT` | 10752 to 14496 |
| 83059 | `ROM/376/81.DAT` | 40864 |
| 83090–83094 (5 files) | `ROM/317/21.DAT` to `ROM/320/5.DAT` | 11344 to 22576 |
| 83096 | `ROM/320/6.DAT` | 22912 |
| 83100 | `ROM/320/7.DAT` | 12848 |
| 83102 | `ROM/320/8.DAT` | 23632 |
| 83106–83108 (3 files) | `ROM/325/83.DAT` to `ROM/325/85.DAT` | 17136 to 25312 |
| 83110–83112 (3 files) | `ROM/325/86.DAT` to `ROM/327/81.DAT` | 20032 to 22624 |
| 83114–83116 (3 files) | `ROM/327/82.DAT` to `ROM/332/11.DAT` | 14304 to 20816 |
| 83118 | `ROM/332/12.DAT` | 20448 |
| 83122 | `ROM/332/13.DAT` | 12144 |
| 83124 | `ROM/332/14.DAT` | 15136 |
| 83126 | `ROM/332/15.DAT` | 20832 |
| 83129 | `ROM/332/16.DAT` | 18240 |
| 83131–83136 (6 files) | `ROM/332/17.DAT` to `ROM/337/21.DAT` | 15296 to 24800 |
| 83138–83141 (4 files) | `ROM/337/22.DAT` to `ROM/345/23.DAT` | 13536 to 42256 |
| 83143–83144 (2 files) | `ROM/345/24.DAT` to `ROM/345/25.DAT` | 19872 to 26208 |
| 83146 | `ROM/345/26.DAT` | 23520 |
| 83150 | `ROM/345/27.DAT` | 23728 |
| 83152 | `ROM/345/28.DAT` | 27760 |
| 83154 | `ROM/341/97.DAT` | 18480 |
| 83158 | `ROM/380/39.DAT` | 54624 |
| 83165–83168 (4 files) | `ROM/354/106.DAT` to `ROM/362/85.DAT` | 19072 to 26624 |
| 83170 | `ROM/354/5.DAT` | 23792 |
| 83172–83173 (2 files) | `ROM/368/63.DAT` to `ROM/355/23.DAT` | 22752 to 25968 |
| 83176 | `ROM/355/0.DAT` | 20656 |
| 83179 | `ROM/368/64.DAT` | 15632 |
| 83181 | `ROM/352/81.DAT` | 17312 |
| 83184 | `ROM/353/15.DAT` | 11936 |
| 83186–83188 (3 files) | `ROM/363/14.DAT` to `ROM/365/19.DAT` | 10000 to 12832 |
| 83190 | `ROM/355/116.DAT` | 35424 |
| 83194 | `ROM/357/3.DAT` | 20768 |
| 83197 | `ROM/357/4.DAT` | 15568 |
| 83199 | `ROM/357/5.DAT` | 18240 |
| 83201–83202 (2 files) | `ROM/357/6.DAT` to `ROM/357/7.DAT` | 18736 to 19840 |
| 83205–83210 (6 files) | `ROM/380/23.DAT` to `ROM/358/81.DAT` | 10752 to 25440 |
| 83213–83214 (2 files) | `ROM/357/121.DAT` to `ROM/358/119.DAT` | 10784 to 30736 |
| 83217–83220 (4 files) | `ROM/358/15.DAT` to `ROM/359/125.DAT` | 13040 to 30608 |
| 83222 | `ROM/359/126.DAT` | 13904 |
| 83226 | `ROM/359/127.DAT` | 10272 |
| 83228 | `ROM/360/0.DAT` | 11184 |
| 83230–83231 (2 files) | `ROM/361/3.DAT` to `ROM/361/4.DAT` | 24400 to 39680 |
| 83233 | `ROM/361/5.DAT` | 30576 |
| 83237 | `ROM/361/6.DAT` | 26224 |
| 83239 | `ROM/361/7.DAT` | 21968 |
| 83241 | `ROM/361/46.DAT` | 29888 |
| 83243 | `ROM/361/112.DAT` | 20192 |
| 83245 | `ROM/362/86.DAT` | 18720 |
| 83248–83249 (2 files) | `ROM/372/48.DAT` to `ROM/363/47.DAT` | 13680 to 23296 |
| 83256–83257 (2 files) | `ROM/369/20.DAT` to `ROM/368/65.DAT` | 17792 to 30320 |
| 83259–83260 (2 files) | `ROM/368/66.DAT` to `ROM/368/67.DAT` | 11344 to 12768 |
| 83262 | `ROM/368/68.DAT` | 20736 |
| 83265 | `ROM/368/69.DAT` | 18576 |
| 83267 | `ROM/368/70.DAT` | 21440 |
| 83269–83270 (2 files) | `ROM/364/62.DAT` to `ROM/370/85.DAT` | 53856 to 66640 |
| 83274–83276 (3 files) | `ROM/370/26.DAT` to `ROM/370/28.DAT` | 10752 to 14496 |
| 83315 | `ROM/376/83.DAT` | 40864 |
| 83346–83350 (5 files) | `ROM/317/22.DAT` to `ROM/320/11.DAT` | 11344 to 22576 |
| 83352 | `ROM/320/12.DAT` | 22912 |
| 83356 | `ROM/320/13.DAT` | 12848 |
| 83358 | `ROM/320/14.DAT` | 23632 |
| 83362–83364 (3 files) | `ROM/325/87.DAT` to `ROM/325/89.DAT` | 17136 to 25312 |
| 83366–83368 (3 files) | `ROM/325/90.DAT` to `ROM/327/83.DAT` | 20032 to 22624 |
| 83370–83372 (3 files) | `ROM/327/84.DAT` to `ROM/332/21.DAT` | 14304 to 20816 |
| 83374 | `ROM/332/22.DAT` | 20448 |
| 83378 | `ROM/332/23.DAT` | 12144 |
| 83380 | `ROM/332/24.DAT` | 15136 |
| 83382 | `ROM/332/25.DAT` | 20832 |
| 83385 | `ROM/332/26.DAT` | 18240 |
| 83387–83392 (6 files) | `ROM/332/27.DAT` to `ROM/337/26.DAT` | 15296 to 24800 |
| 83394–83397 (4 files) | `ROM/337/27.DAT` to `ROM/345/30.DAT` | 13536 to 42256 |
| 83399–83400 (2 files) | `ROM/345/31.DAT` to `ROM/345/32.DAT` | 19872 to 26208 |
| 83402 | `ROM/345/33.DAT` | 23520 |
| 83406 | `ROM/345/34.DAT` | 23728 |
| 83408 | `ROM/345/35.DAT` | 27760 |
| 83410 | `ROM/341/98.DAT` | 18480 |
| 83414 | `ROM/380/40.DAT` | 54624 |
| 83421–83424 (4 files) | `ROM/354/107.DAT` to `ROM/362/87.DAT` | 19072 to 26624 |
| 83426 | `ROM/354/6.DAT` | 23792 |
| 83428–83429 (2 files) | `ROM/368/72.DAT` to `ROM/355/24.DAT` | 22752 to 25968 |
| 83432 | `ROM/355/1.DAT` | 20656 |
| 83435 | `ROM/368/73.DAT` | 15632 |
| 83437 | `ROM/352/82.DAT` | 17312 |
| 83440 | `ROM/353/16.DAT` | 11936 |
| 83442–83444 (3 files) | `ROM/363/16.DAT` to `ROM/365/20.DAT` | 10000 to 12832 |
| 83446 | `ROM/355/117.DAT` | 35424 |
| 83450 | `ROM/357/8.DAT` | 20768 |
| 83453 | `ROM/357/9.DAT` | 15568 |
| 83455 | `ROM/357/10.DAT` | 18240 |
| 83457–83458 (2 files) | `ROM/357/11.DAT` to `ROM/357/12.DAT` | 18736 to 19840 |
| 83461–83466 (6 files) | `ROM/380/24.DAT` to `ROM/358/84.DAT` | 10752 to 25440 |
| 83469–83470 (2 files) | `ROM/357/122.DAT` to `ROM/358/121.DAT` | 10784 to 30736 |
| 83473–83476 (4 files) | `ROM/358/16.DAT` to `ROM/360/2.DAT` | 13040 to 30608 |
| 83478 | `ROM/360/3.DAT` | 13904 |
| 83482 | `ROM/360/4.DAT` | 10272 |
| 83484 | `ROM/360/5.DAT` | 11184 |
| 83486–83487 (2 files) | `ROM/361/8.DAT` to `ROM/361/9.DAT` | 24400 to 39680 |
| 83489 | `ROM/361/10.DAT` | 30576 |
| 83493 | `ROM/361/11.DAT` | 26224 |
| 83495 | `ROM/361/12.DAT` | 21968 |
| 83497 | `ROM/361/49.DAT` | 29888 |
| 83499 | `ROM/361/113.DAT` | 20192 |
| 83501 | `ROM/362/88.DAT` | 18720 |
| 83504–83505 (2 files) | `ROM/372/49.DAT` to `ROM/363/48.DAT` | 13680 to 23296 |
| 83512–83513 (2 files) | `ROM/369/21.DAT` to `ROM/368/74.DAT` | 17792 to 30320 |
| 83515–83516 (2 files) | `ROM/368/75.DAT` to `ROM/368/76.DAT` | 11344 to 12768 |
| 83518 | `ROM/368/77.DAT` | 20736 |
| 83521 | `ROM/368/78.DAT` | 18576 |
| 83523 | `ROM/368/79.DAT` | 21440 |
| 83525–83526 (2 files) | `ROM/364/63.DAT` to `ROM/370/86.DAT` | 53856 to 66640 |
| 83530–83532 (3 files) | `ROM/370/29.DAT` to `ROM/370/31.DAT` | 10752 to 14496 |
| 83571 | `ROM/376/85.DAT` | 40864 |
| 83602–83606 (5 files) | `ROM/317/23.DAT` to `ROM/320/17.DAT` | 11344 to 22576 |
| 83608 | `ROM/320/18.DAT` | 22912 |
| 83612 | `ROM/320/19.DAT` | 12848 |
| 83614 | `ROM/320/20.DAT` | 23632 |
| 83618–83620 (3 files) | `ROM/325/91.DAT` to `ROM/325/93.DAT` | 17136 to 25312 |
| 83622–83624 (3 files) | `ROM/325/94.DAT` to `ROM/327/85.DAT` | 20032 to 22624 |
| 83626–83628 (3 files) | `ROM/327/86.DAT` to `ROM/332/31.DAT` | 14304 to 20816 |
| 83630 | `ROM/332/32.DAT` | 20448 |
| 83634 | `ROM/332/33.DAT` | 12144 |
| 83636 | `ROM/332/34.DAT` | 15136 |
| 83638 | `ROM/332/35.DAT` | 20832 |
| 83641 | `ROM/332/36.DAT` | 18240 |
| 83643–83648 (6 files) | `ROM/332/37.DAT` to `ROM/337/31.DAT` | 15296 to 24800 |
| 83650–83653 (4 files) | `ROM/337/32.DAT` to `ROM/345/37.DAT` | 13536 to 42256 |
| 83655–83656 (2 files) | `ROM/345/38.DAT` to `ROM/345/39.DAT` | 19872 to 26208 |
| 83658 | `ROM/345/40.DAT` | 23520 |
| 83662 | `ROM/345/41.DAT` | 23728 |
| 83664 | `ROM/345/42.DAT` | 27760 |
| 83666 | `ROM/341/99.DAT` | 18480 |
| 83670 | `ROM/380/41.DAT` | 54624 |
| 83677–83680 (4 files) | `ROM/354/108.DAT` to `ROM/362/89.DAT` | 19072 to 26624 |
| 83682 | `ROM/354/7.DAT` | 23792 |
| 83684–83685 (2 files) | `ROM/368/81.DAT` to `ROM/355/25.DAT` | 22752 to 25968 |
| 83688 | `ROM/355/2.DAT` | 20656 |
| 83691 | `ROM/368/82.DAT` | 15632 |
| 83693 | `ROM/352/83.DAT` | 17312 |
| 83696 | `ROM/353/17.DAT` | 11936 |
| 83698–83700 (3 files) | `ROM/363/18.DAT` to `ROM/365/21.DAT` | 10000 to 12832 |
| 83702 | `ROM/355/118.DAT` | 35424 |
| 83706 | `ROM/357/13.DAT` | 20768 |
| 83709 | `ROM/357/14.DAT` | 15568 |
| 83711 | `ROM/357/15.DAT` | 18240 |
| 83713–83714 (2 files) | `ROM/357/16.DAT` to `ROM/357/17.DAT` | 18736 to 19840 |
| 83717–83722 (6 files) | `ROM/380/25.DAT` to `ROM/358/87.DAT` | 10752 to 25440 |
| 83725–83726 (2 files) | `ROM/357/123.DAT` to `ROM/358/123.DAT` | 10784 to 30736 |
| 83729–83732 (4 files) | `ROM/358/17.DAT` to `ROM/360/7.DAT` | 13040 to 30608 |
| 83734 | `ROM/360/8.DAT` | 13904 |
| 83738 | `ROM/360/9.DAT` | 10272 |
| 83740 | `ROM/360/10.DAT` | 11184 |
| 83742–83743 (2 files) | `ROM/361/13.DAT` to `ROM/361/14.DAT` | 24400 to 39680 |
| 83745 | `ROM/361/15.DAT` | 30576 |
| 83749 | `ROM/361/16.DAT` | 26224 |
| 83751 | `ROM/361/17.DAT` | 21968 |
| 83753 | `ROM/361/52.DAT` | 29888 |
| 83755 | `ROM/361/114.DAT` | 20192 |
| 83757 | `ROM/362/90.DAT` | 18720 |
| 83760–83761 (2 files) | `ROM/372/50.DAT` to `ROM/363/49.DAT` | 13680 to 23296 |
| 83768–83769 (2 files) | `ROM/369/22.DAT` to `ROM/368/83.DAT` | 17792 to 30320 |
| 83771–83772 (2 files) | `ROM/368/84.DAT` to `ROM/368/85.DAT` | 11344 to 12768 |
| 83774 | `ROM/368/86.DAT` | 20736 |
| 83777 | `ROM/368/87.DAT` | 18576 |
| 83779 | `ROM/368/88.DAT` | 21440 |
| 83781–83782 (2 files) | `ROM/364/64.DAT` to `ROM/370/87.DAT` | 53856 to 66640 |
| 83786–83788 (3 files) | `ROM/370/32.DAT` to `ROM/370/34.DAT` | 10752 to 14496 |
| 83791 | `ROM/309/10.DAT` | 7957280 |
| 83806–83809 (4 files) | `ROM/332/96.DAT` to `ROM/351/57.DAT` | 254544 to 1208992 |
| 83891–83916 (26 files) | `ROM9/0/3.DAT` to `ROM9/8/10.DAT` | 4712688 to 13424032 |
| 83920 | `ROM/306/54.DAT` | 7420560 |
| 83923–83924 (2 files) | `ROM/332/99.DAT` to `ROM/337/59.DAT` | 9911584 to 13027936 |
| 83926–83928 (3 files) | `ROM/342/73.DAT` to `ROM/342/74.DAT` | 3138192 to 12242944 |
| 83933–83934 (2 files) | `ROM/361/85.DAT` to `ROM/378/99.DAT` | 12175968 to 12458640 |
| 83936 | `ROM5/0/30.DAT` | 1695792 |
| 86791–86980 (190 files) | `ROM/13/38.DAT` to `ROM/302/122.DAT` | 208 to 544768 |
| 86982–87373 (392 files) | `ROM/303/2.DAT` to `ROM/387/5.DAT` | 16576 to 718864 |
| 87815 | `ROM9/0/1.DAT` | 543424 |
| 87825–87831 (7 files) | `ROM/293/99.DAT` to `ROM/293/105.DAT` | 121856 to 426048 |
| 87833–87851 (19 files) | `ROM/293/107.DAT` to `ROM/293/125.DAT` | 126992 to 446064 |
| 87854–87861 (8 files) | `ROM/294/0.DAT` to `ROM/294/7.DAT` | 118640 to 427312 |
| 87864–87871 (8 files) | `ROM/294/10.DAT` to `ROM/294/17.DAT` | 83920 to 383216 |
| 87874–87891 (18 files) | `ROM/294/20.DAT` to `ROM/294/37.DAT` | 105520 to 510864 |
| 87894 | `ROM/294/40.DAT` | 83296 |
| 88035–88069 (35 files) | `ROM/295/53.DAT` to `ROM/295/80.DAT` | 233504 to 450704 |
| 89571–89605 (35 files) | `ROM/296/21.DAT` to `ROM/296/48.DAT` | 233088 to 453744 |
| 91107–91141 (35 files) | `ROM/296/117.DAT` to `ROM/297/16.DAT` | 231968 to 455072 |
| 92643–92677 (35 files) | `ROM/297/85.DAT` to `ROM/297/112.DAT` | 234192 to 453088 |
| 93160–93165 (6 files) | `ROM/297/122.DAT` to `ROM/297/127.DAT` | 18640 to 23456 |
| 93169 | `ROM/297/126.DAT` | 22784 |
| 93672–93677 (6 files) | `ROM/298/26.DAT` to `ROM/298/31.DAT` | 18320 to 23264 |
| 93681 | `ROM/298/30.DAT` | 22656 |
| 94179–94213 (35 files) | `ROM/298/53.DAT` to `ROM/298/80.DAT` | 209680 to 448640 |
| 95715–95749 (35 files) | `ROM/299/21.DAT` to `ROM/299/55.DAT` | 215072 to 459024 |
| 97251–97285 (35 files) | `ROM/299/126.DAT` to `ROM/300/25.DAT` | 233200 to 456848 |
| 98819–98850 (32 files) | `ROM/326/49.DAT` to `ROM/28/8.DAT` | 54384 to 101488 |
| 98979–99010 (32 files) | `ROM/326/50.DAT` to `ROM/32/112.DAT` | 53136 to 101792 |
| 99139–99170 (32 files) | `ROM/326/51.DAT` to `ROM/37/84.DAT` | 55312 to 103872 |
| 99299–99330 (32 files) | `ROM/326/52.DAT` to `ROM/42/57.DAT` | 53552 to 106608 |
| 99459–99490 (32 files) | `ROM/326/53.DAT` to `ROM/372/56.DAT` | 56752 to 97472 |
| 99619–99650 (32 files) | `ROM/326/55.DAT` to `ROM/52/14.DAT` | 53616 to 116112 |
| 99779–99810 (32 files) | `ROM/326/56.DAT` to `ROM/56/112.DAT` | 57264 to 113648 |
| 99907–100028 (122 files) | `ROM/309/20.DAT` to `ROM/310/13.DAT` | 251632 to 2131392 |
| 100035–100071 (37 files) | `ROM/341/100.DAT` to `ROM/365/29.DAT` | 13552 to 1177296 |
| 100073–100099 (27 files) | `ROM/369/24.DAT` to `ROM/380/3.DAT` | 47520 to 1460800 |
| 100507–100519 (13 files) | `ROM/321/64.DAT` to `ROM/378/110.DAT` | 5776 to 53440 |
| 101739–101904 (166 files) | `ROM/345/47.DAT` to `ROM/384/107.DAT` | 40208 to 2489872 |
| 102239–102244 (6 files) | `ROM/339/41.DAT` to `ROM/339/46.DAT` | 236496 to 598672 |
| 102249–102254 (6 files) | `ROM/339/51.DAT` to `ROM/339/56.DAT` | 134864 to 576640 |
| 102259–102264 (6 files) | `ROM/339/61.DAT` to `ROM/339/66.DAT` | 264400 to 619360 |
| 102269–102274 (6 files) | `ROM/339/71.DAT` to `ROM/339/76.DAT` | 259488 to 598832 |
| 102279–102284 (6 files) | `ROM/339/81.DAT` to `ROM/339/86.DAT` | 107456 to 499520 |
| 102289–102294 (6 files) | `ROM/339/91.DAT` to `ROM/339/96.DAT` | 293344 to 664768 |
| 102299–102304 (6 files) | `ROM/339/101.DAT` to `ROM/339/106.DAT` | 288864 to 671040 |
| 102449–102487 (39 files) | `ROM/10/9.DAT` to `ROM/378/108.DAT` | 1648 to 758400 |
| 102705–102737 (33 files) | `ROM/351/100.DAT` to `ROM/372/17.DAT` | 50240 to 548352 |
| 102739–102743 (5 files) | `ROM/375/105.DAT` to `ROM/384/109.DAT` | 206624 to 483536 |
| 102768 | `ROM/351/104.DAT` | 222080 |
| 103026–103088 (63 files) | `ROM/28/8.DAT` to `ROM/28/8.DAT` | 54384 to 54384 |
| 103346–103408 (63 files) | `ROM/32/112.DAT` to `ROM/32/112.DAT` | 53136 to 53136 |
| 103666–103728 (63 files) | `ROM/37/84.DAT` to `ROM/37/84.DAT` | 55312 to 55312 |
| 103986–104048 (63 files) | `ROM/42/57.DAT` to `ROM/42/57.DAT` | 53552 to 53552 |
| 104306–104368 (63 files) | `ROM/47/18.DAT` to `ROM/47/18.DAT` | 33984 to 33984 |
| 104626–104688 (63 files) | `ROM/52/14.DAT` to `ROM/52/14.DAT` | 53616 to 53616 |
| 104946–105008 (63 files) | `ROM/56/112.DAT` to `ROM/56/112.DAT` | 57264 to 57264 |
| 105201–105202 (2 files) | `ROM/370/93.DAT` to `ROM/370/126.DAT` | 10768 to 21936 |
| 105204–105213 (10 files) | `ROM/371/76.DAT` to `ROM/374/103.DAT` | 14432 to 25984 |
| 105215 | `ROM/374/104.DAT` | 10896 |
| 105219 | `ROM/374/105.DAT` | 10704 |
| 105221 | `ROM/374/106.DAT` | 15024 |
| 105223–105224 (2 files) | `ROM/376/87.DAT` to `ROM/376/88.DAT` | 27632 to 31328 |
| 105226 | `ROM/376/89.DAT` | 23904 |
| 105230 | `ROM/376/90.DAT` | 23712 |
| 105232 | `ROM/376/91.DAT` | 28032 |
| 105234–105236 (3 files) | `ROM/377/115.DAT` to `ROM/377/117.DAT` | 12736 to 13744 |
| 105240 | `ROM/377/118.DAT` | 12096 |
| 105242 | `ROM/377/119.DAT` | 12176 |
| 105244–105246 (3 files) | `ROM/381/0.DAT` to `ROM/382/127.DAT` | 10560 to 21376 |
| 105255 | `ROM/108/124.DAT` | 12688 |
| 105257–105263 (7 files) | `ROM/385/37.DAT` to `ROM/385/102.DAT` | 17024 to 25248 |
| 105265 | `ROM/385/103.DAT` | 24000 |
| 105269 | `ROM/385/104.DAT` | 10560 |
| 105271 | `ROM/385/105.DAT` | 18864 |
| 105273 | `ROM/386/119.DAT` | 17312 |
| 105275 | `ROM/387/73.DAT` | 15472 |
| 105501–105502 (2 files) | `ROM/370/94.DAT` to `ROM/370/127.DAT` | 10768 to 21936 |
| 105504–105513 (10 files) | `ROM/371/77.DAT` to `ROM/374/108.DAT` | 14432 to 25984 |
| 105515 | `ROM/374/109.DAT` | 10896 |
| 105519 | `ROM/374/110.DAT` | 10704 |
| 105521 | `ROM/374/111.DAT` | 15024 |
| 105523–105524 (2 files) | `ROM/376/92.DAT` to `ROM/376/93.DAT` | 27632 to 31328 |
| 105526 | `ROM/376/94.DAT` | 23904 |
| 105530 | `ROM/376/95.DAT` | 23712 |
| 105532 | `ROM/376/96.DAT` | 28032 |
| 105534–105536 (3 files) | `ROM/377/120.DAT` to `ROM/377/122.DAT` | 12736 to 13744 |
| 105540 | `ROM/377/123.DAT` | 12096 |
| 105542 | `ROM/377/124.DAT` | 12176 |
| 105544–105546 (3 files) | `ROM/381/1.DAT` to `ROM/383/0.DAT` | 10560 to 21376 |
| 105555 | `ROM/110/43.DAT` | 12688 |
| 105557–105563 (7 files) | `ROM/385/40.DAT` to `ROM/385/108.DAT` | 17024 to 25248 |
| 105565 | `ROM/385/109.DAT` | 24000 |
| 105569 | `ROM/385/110.DAT` | 10560 |
| 105571 | `ROM/385/111.DAT` | 18864 |
| 105573 | `ROM/386/120.DAT` | 17312 |
| 105575 | `ROM/387/74.DAT` | 15472 |
| 105801–105802 (2 files) | `ROM/370/95.DAT` to `ROM/371/0.DAT` | 10768 to 21936 |
| 105804–105813 (10 files) | `ROM/371/78.DAT` to `ROM/374/113.DAT` | 14432 to 25984 |
| 105815 | `ROM/374/114.DAT` | 10896 |
| 105819 | `ROM/374/115.DAT` | 10704 |
| 105821 | `ROM/374/116.DAT` | 15024 |
| 105823–105824 (2 files) | `ROM/376/97.DAT` to `ROM/376/98.DAT` | 27632 to 31328 |
| 105826 | `ROM/376/99.DAT` | 23904 |
| 105830 | `ROM/376/100.DAT` | 23712 |
| 105832 | `ROM/376/101.DAT` | 28032 |
| 105834–105836 (3 files) | `ROM/377/125.DAT` to `ROM/377/127.DAT` | 12736 to 13744 |
| 105840 | `ROM/378/0.DAT` | 12096 |
| 105842 | `ROM/378/1.DAT` | 12176 |
| 105844–105846 (3 files) | `ROM/381/2.DAT` to `ROM/383/1.DAT` | 10560 to 21376 |
| 105855 | `ROM/111/90.DAT` | 12688 |
| 105857–105863 (7 files) | `ROM/385/43.DAT` to `ROM/385/114.DAT` | 17024 to 25248 |
| 105865 | `ROM/385/115.DAT` | 24000 |
| 105869 | `ROM/385/116.DAT` | 10560 |
| 105871 | `ROM/385/117.DAT` | 18864 |
| 105873 | `ROM/386/121.DAT` | 17312 |
| 105875 | `ROM/387/75.DAT` | 15472 |
| 106101–106102 (2 files) | `ROM/370/96.DAT` to `ROM/371/1.DAT` | 10768 to 21936 |
| 106104–106113 (10 files) | `ROM/371/79.DAT` to `ROM/374/118.DAT` | 14432 to 25984 |
| 106115 | `ROM/374/119.DAT` | 10896 |
| 106119 | `ROM/374/120.DAT` | 10704 |
| 106121 | `ROM/374/121.DAT` | 15024 |
| 106123–106124 (2 files) | `ROM/376/102.DAT` to `ROM/376/103.DAT` | 27632 to 31328 |
| 106126 | `ROM/376/104.DAT` | 23904 |
| 106130 | `ROM/376/105.DAT` | 23712 |
| 106132 | `ROM/376/106.DAT` | 28032 |
| 106134–106136 (3 files) | `ROM/378/2.DAT` to `ROM/378/4.DAT` | 12736 to 13744 |
| 106140 | `ROM/378/5.DAT` | 12096 |
| 106142 | `ROM/378/6.DAT` | 12176 |
| 106144–106146 (3 files) | `ROM/381/3.DAT` to `ROM/383/2.DAT` | 10560 to 21376 |
| 106155 | `ROM/112/125.DAT` | 12688 |
| 106157–106163 (7 files) | `ROM/385/46.DAT` to `ROM/385/120.DAT` | 17024 to 25248 |
| 106165 | `ROM/385/121.DAT` | 24000 |
| 106169 | `ROM/385/122.DAT` | 10560 |
| 106171 | `ROM/385/123.DAT` | 18864 |
| 106173 | `ROM/386/122.DAT` | 17312 |
| 106175 | `ROM/387/76.DAT` | 15472 |
| 106401–106402 (2 files) | `ROM/370/97.DAT` to `ROM/371/2.DAT` | 10768 to 21936 |
| 106404–106413 (10 files) | `ROM/371/80.DAT` to `ROM/374/123.DAT` | 14432 to 25984 |
| 106415 | `ROM/374/124.DAT` | 10896 |
| 106419 | `ROM/374/125.DAT` | 10704 |
| 106421 | `ROM/374/126.DAT` | 15024 |
| 106423–106424 (2 files) | `ROM/376/107.DAT` to `ROM/376/108.DAT` | 27632 to 31328 |
| 106426 | `ROM/376/109.DAT` | 23904 |
| 106430 | `ROM/376/110.DAT` | 23712 |
| 106432 | `ROM/376/111.DAT` | 28032 |
| 106434–106436 (3 files) | `ROM/378/7.DAT` to `ROM/378/9.DAT` | 12736 to 13744 |
| 106440 | `ROM/378/10.DAT` | 12096 |
| 106442 | `ROM/378/11.DAT` | 12176 |
| 106444–106446 (3 files) | `ROM/381/4.DAT` to `ROM/383/3.DAT` | 10560 to 21376 |
| 106455 | `ROM/114/38.DAT` | 12688 |
| 106457–106463 (7 files) | `ROM/385/49.DAT` to `ROM/385/126.DAT` | 17024 to 25248 |
| 106465 | `ROM/385/127.DAT` | 24000 |
| 106469 | `ROM/386/0.DAT` | 10560 |
| 106471 | `ROM/386/1.DAT` | 18864 |
| 106473 | `ROM/386/123.DAT` | 17312 |
| 106475 | `ROM/387/77.DAT` | 15472 |
| 106701–106702 (2 files) | `ROM/370/98.DAT` to `ROM/371/3.DAT` | 10768 to 21936 |
| 106704–106713 (10 files) | `ROM/371/81.DAT` to `ROM/375/0.DAT` | 14432 to 25984 |
| 106715 | `ROM/375/1.DAT` | 10896 |
| 106719 | `ROM/375/2.DAT` | 10704 |
| 106721 | `ROM/375/3.DAT` | 15024 |
| 106723–106724 (2 files) | `ROM/376/112.DAT` to `ROM/376/113.DAT` | 27632 to 31328 |
| 106726 | `ROM/376/114.DAT` | 23904 |
| 106730 | `ROM/376/115.DAT` | 23712 |
| 106732 | `ROM/376/116.DAT` | 28032 |
| 106734–106736 (3 files) | `ROM/378/12.DAT` to `ROM/378/14.DAT` | 12736 to 13744 |
| 106740 | `ROM/378/15.DAT` | 12096 |
| 106742 | `ROM/378/16.DAT` | 12176 |
| 106744–106746 (3 files) | `ROM/381/5.DAT` to `ROM/383/4.DAT` | 10560 to 21376 |
| 106755 | `ROM/115/85.DAT` | 12688 |
| 106757–106763 (7 files) | `ROM/385/52.DAT` to `ROM/386/4.DAT` | 17024 to 25248 |
| 106765 | `ROM/386/5.DAT` | 24000 |
| 106769 | `ROM/386/6.DAT` | 10560 |
| 106771 | `ROM/386/7.DAT` | 18864 |
| 106773 | `ROM/386/124.DAT` | 17312 |
| 106775 | `ROM/387/78.DAT` | 15472 |
| 107001–107002 (2 files) | `ROM/370/99.DAT` to `ROM/371/4.DAT` | 10768 to 21936 |
| 107004–107013 (10 files) | `ROM/371/82.DAT` to `ROM/375/5.DAT` | 14432 to 25984 |
| 107015 | `ROM/375/6.DAT` | 10896 |
| 107019 | `ROM/375/7.DAT` | 10704 |
| 107021 | `ROM/375/8.DAT` | 15024 |
| 107023–107024 (2 files) | `ROM/376/117.DAT` to `ROM/376/118.DAT` | 27632 to 31328 |
| 107026 | `ROM/376/119.DAT` | 23904 |
| 107030 | `ROM/376/120.DAT` | 23712 |
| 107032 | `ROM/376/121.DAT` | 28032 |
| 107034–107036 (3 files) | `ROM/378/17.DAT` to `ROM/378/19.DAT` | 12736 to 13744 |
| 107040 | `ROM/378/20.DAT` | 12096 |
| 107042 | `ROM/378/21.DAT` | 12176 |
| 107044–107046 (3 files) | `ROM/381/6.DAT` to `ROM/383/5.DAT` | 10560 to 21376 |
| 107055 | `ROM/116/126.DAT` | 12688 |
| 107057–107063 (7 files) | `ROM/385/55.DAT` to `ROM/386/10.DAT` | 17024 to 25248 |
| 107065 | `ROM/386/11.DAT` | 24000 |
| 107069 | `ROM/386/12.DAT` | 10560 |
| 107071 | `ROM/386/13.DAT` | 18864 |
| 107073 | `ROM/386/125.DAT` | 17312 |
| 107075 | `ROM/387/79.DAT` | 15472 |
| 107301–107346 (46 files) | `ROM/370/100.DAT` to `ROM/382/120.DAT` | 10560 to 31328 |
| 107355–107375 (21 files) | `ROM/29/36.DAT` to `ROM/387/80.DAT` | 10560 to 38416 |
| 107386–107584 (199 files) | `ROM/29/24.DAT` to `ROM/29/24.DAT` | 12240 to 12240 |
| 107586–107599 (14 files) | `ROM/29/21.DAT` to `ROM/29/21.DAT` | 11792 to 11792 |
| 107601–107646 (46 files) | `ROM/370/101.DAT` to `ROM/382/121.DAT` | 10560 to 31328 |
| 107655–107675 (21 files) | `ROM/34/12.DAT` to `ROM/387/81.DAT` | 10560 to 38416 |
| 107686–107884 (199 files) | `ROM/34/0.DAT` to `ROM/34/0.DAT` | 11904 to 11904 |
| 107886–107899 (14 files) | `ROM/33/125.DAT` to `ROM/33/125.DAT` | 11792 to 11792 |
| 107901–107946 (46 files) | `ROM/370/102.DAT` to `ROM/382/122.DAT` | 10560 to 31328 |
| 107955–107975 (21 files) | `ROM/38/108.DAT` to `ROM/387/82.DAT` | 10560 to 38416 |
| 107986–108184 (199 files) | `ROM/38/96.DAT` to `ROM/38/96.DAT` | 12192 to 12192 |
| 108186–108199 (14 files) | `ROM/38/93.DAT` to `ROM/38/93.DAT` | 11792 to 11792 |
| 108201–108246 (46 files) | `ROM/370/103.DAT` to `ROM/382/123.DAT` | 10560 to 31328 |
| 108255–108275 (21 files) | `ROM/43/81.DAT` to `ROM/387/83.DAT` | 10560 to 38416 |
| 108286–108484 (199 files) | `ROM/43/69.DAT` to `ROM/43/69.DAT` | 12192 to 12192 |
| 108486–108499 (14 files) | `ROM/43/66.DAT` to `ROM/43/66.DAT` | 11792 to 11792 |
| 108501–108546 (46 files) | `ROM/370/104.DAT` to `ROM/382/124.DAT` | 10560 to 31328 |
| 108555–108575 (21 files) | `ROM/48/42.DAT` to `ROM/387/84.DAT` | 10560 to 38416 |
| 108586–108784 (199 files) | `ROM/48/30.DAT` to `ROM/48/30.DAT` | 11904 to 11904 |
| 108786–108799 (14 files) | `ROM/48/27.DAT` to `ROM/48/27.DAT` | 11792 to 11792 |
| 108801–108846 (46 files) | `ROM/370/105.DAT` to `ROM/382/125.DAT` | 10560 to 31328 |
| 108855–108875 (21 files) | `ROM/53/38.DAT` to `ROM/387/85.DAT` | 10560 to 38416 |
| 108886–109084 (199 files) | `ROM/53/26.DAT` to `ROM/53/26.DAT` | 12192 to 12192 |
| 109086–109099 (14 files) | `ROM/53/23.DAT` to `ROM/53/23.DAT` | 11792 to 11792 |
| 109101–109146 (46 files) | `ROM/370/106.DAT` to `ROM/382/126.DAT` | 10560 to 43552 |
| 109155–109175 (21 files) | `ROM/58/8.DAT` to `ROM/387/86.DAT` | 10560 to 38416 |
| 109186–109384 (199 files) | `ROM/57/124.DAT` to `ROM/57/124.DAT` | 12192 to 12192 |
| 109386–109399 (14 files) | `ROM/57/121.DAT` to `ROM/57/121.DAT` | 11792 to 11792 |
| 109401–109415 (15 files) | `ROM/373/61.DAT` to `ROM/373/75.DAT` | 1328 to 41824 |
| 109431–109443 (13 files) | `ROM/373/91.DAT` to `ROM/373/103.DAT` | 4976 to 58720 |

</details>
<!-- xidats:generated:end files -->
