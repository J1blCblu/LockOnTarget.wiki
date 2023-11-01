
> **Note**
For additional info refer to [**Initial Setup**](https://github.com/J1blCblu/LockOnTarget/wiki/1.-Initial-Setup).

## Module Dependency

Add the `LockOnTarget` dependency to your module `.build.cs` file.

```c#
using UnrealBuildTool;

public class LockOnTargetDemo : ModuleRules
{
	public LockOnTargetDemo(ReadOnlyTargetRules Target) : base(Target)
	{
		PCHUsage = PCHUsageMode.UseExplicitOrSharedPCHs;

		PublicDependencyModuleNames.AddRange(new string[]
		{
			"Core",
			"CoreUObject",
			"Engine",
			"InputCore",
			"EnhancedInput",
			"LockOnTarget", //<< This one

		});
	}
}
```

## Construction

Although the example will show how to create **LockOnTargetComponent** and **TargetComponent** in the same class, you are not required to do so.

```c++
//YourCharacter.h

#pragma once

#include "CoreMinimal.h"
#include "GameFramework/Character.h"
#include "DemoCharacter.generated.h"

class UTargetComponent;
class ULockOnTargetComponent;

UCLASS()
class ADemoCharacter : public ACharacter
{
	GENERATED_BODY()

public:

	/** Represents an Invader. */
	UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = TargetLock)
	TObjectPtr<ULockOnTargetComponent> LockOnTarget;

	/** Represents a Target. */
	UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = TargetLock)
	TObjectPtr<UTargetComponent> Target;

};

```

```c++
//YourCharacter.cpp

#include "DemoCharacter.h"

//Related headers.
#include "LockOnTargetComponent.h"
#include "TargetComponent.h"
#include "TargetHandlers/WeightedTargetHandler.h"
#include "LockOnTargetExtensions/WidgetExtension.h"

ADemoCharacter::ADemoCharacter()
{
	Target = CreateDefaultSubobject<UTargetComponent>(TEXT("Target"));
	Target->SetAssociatedComponent(GetMesh()); //Set associated component, which is used for Socket lookup, attachment, etc.
	Target->SetDefaultSocket(TEXT("spine_05")); //Change the default Socket.

	LockOnTarget = CreateDefaultSubobject<ULockOnTargetComponent>(TEXT("LockOnTarget"));

	//TargetHandler setup.
	auto* MyTargetHandler = CreateDefaultSubobject<UWeightedTargetHandler>(TEXT("TargetHandler"));
	LockOnTarget->SetDefaultTargetHandler(MyTargetHandler); //Use SetTargetHandlerByClass<>() in runtime.

	//Although you can setup extensions in the constructor, it's recommended to setup them in a Blueprint subclass to keep dependencies as low as possible.
	auto* WidgetExtension = CreateDefaultSubobject<UWidgetExtension>(TEXT("WidgetExtension"));
	LockOnTarget->AddDefaultExtension(WidgetExtension); //Use AddExtensionByClass<T>() in runtime.
}
```

## Input Setup

Add `void ToggleTarget()` to your class declaration and bind it in `SetupPlayerInputComponent()`.

```c++

//Find or clear the Target.
void ADemoCharacter::ToggleTarget()
{
	LockOnTarget->EnableTargeting();
}

//Switch the Target
void ADemoCharacter::Look(const FInputActionValue& Value)
{
	const FVector2D RawInput = Value.Get<FVector2D>();

	//Look input.

	//It's recommended to pass the raw input.
	LockOnTarget->SwitchTargetYaw(RawInput.X);
	LockOnTarget->SwitchTargetPitch(RawInput.Y);
}

```

## Character Rotation

If you're using `UPawnRotationExtension` to orient the Character you might want to toggle `UCharacterMovementComponent::bOrientRotationToMovement`.

```c++
/***************************************************
 * .h
 */

//Add the following methods in your class declaration.
UFUNCTION()
void OnTargetLocked(class UTargetComponent* Target, FName Socket);

UFUNCTION()
void OnTargetUnlocked(class UTargetComponent* Target, FName Socket);


/***************************************************
 * .cpp
 */

void ADemoCharacter::BeginPlay()
{
	Super::BeginPlay();

	LockOnTarget->OnTargetLocked.AddDynamic(this, &ThisClass::OnTargetLocked);
	LockOnTarget->OnTargetUnlocked.AddDynamic(this, &ThisClass::OnTargetUnlocked);
}

void ADemoCharacter::OnTargetLocked(UTargetComponent* Target, FName Socket)
{
	GetCharacterMovement()->bOrientRotationToMovement = false;
}

void ADemoCharacter::OnTargetUnlocked(UTargetComponent* Target, FName Socket)
{
	GetCharacterMovement()->bOrientRotationToMovement = true;
}
```
