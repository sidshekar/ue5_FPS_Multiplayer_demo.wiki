Welcome to the ue5_FPS_Multiplayer_demo wiki!


//////////////////////////////////////////////////////////////////// PlayerController.h

public:
	// Make it replicated
	// Set replicated rule
	UPROPERTY(Replicated, BlueprintReadOnly, Category = "Gameplay");
	bool bIsCarryingObjective;


////////////////////////////////////////////////////////////////////////////// END ZONE
--------------------------------------------------------------------------------------

.h
----
#include "CoreMinimal.h"
#include "GameFramework/Actor.h"
#include "ThirdPersonMPEZone.generated.h"

UCLASS()
class THIRDPERSONMP_API AThirdPersonMPEZone : public AActor
{
	GENERATED_BODY()
	
public:	
	// Sets default values for this actor's properties
	AThirdPersonMPEZone();

protected:
	// Called when the game starts or when spawned
	virtual void BeginPlay() override;

	UPROPERTY(VisibleAnywhere, Category = "Components")
	class UBoxComponent* BoxComponent;

	UFUNCTION()
	void HandleOverlap(UPrimitiveComponent* OverlappedComponent,
		AActor* OtherActor,
		UPrimitiveComponent* OtherComp,
		int32 OtherBodyIndex,
		bool bFromSeep,
		const FHitResult& SweepResult);

public:	
	// Called every frame
	virtual void Tick(float DeltaTime) override;

	UPROPERTY(EditDefaultsOnly, Category = "Sounds");
	USoundBase* ObjectiveMissingSound;

};

.cpp
---
#include "Components/BoxComponent.h"
#include "ThirdPersonMPEZone.h"
#include "ThirdPersonMPCharacter.h"
#include "ThirdPersonMPGameMode.h"

//Playsound
#include"Kismet/GameplayStatics.h"

// Sets default values
AThirdPersonMPEZone::AThirdPersonMPEZone() {

 	// Set this actor to call Tick() every frame.  You can turn this off to improve performance if you don't need it.
	PrimaryActorTick.bCanEverTick = true;

	BoxComponent = CreateDefaultSubobject<UBoxComponent>(TEXT("BoxComponent"));
	BoxComponent->SetCollisionEnabled(ECollisionEnabled:: QueryOnly);
	BoxComponent->SetCollisionResponseToAllChannels(ECR_Ignore); // E Collsion Response
	BoxComponent->SetCollisionResponseToChannel(ECC_Pawn, ECR_Overlap);
	BoxComponent->SetBoxExtent(FVector(200.0f));

	RootComponent = BoxComponent;

	BoxComponent->SetHiddenInGame(false);

	// Simialar to actorBeginOverlap
	BoxComponent->OnComponentBeginOverlap.AddDynamic(this, &AThirdPersonMPEZone::HandleOverlap);
}

// Called when the game starts or when spawned
void AThirdPersonMPEZone::BeginPlay(){
	Super::BeginPlay();	
}

// Called every frame
void AThirdPersonMPEZone::Tick(float DeltaTime) {
	Super::Tick(DeltaTime);

}


void AThirdPersonMPEZone::HandleOverlap(UPrimitiveComponent* OverlappedComponent,
	AActor* OtherActor,
	UPrimitiveComponent* OtherComp,
	int32 OtherBodyIndex,
	bool bFromSeep, 
	const FHitResult& SweepResult){


	AThirdPersonMPCharacter* mCharacter = Cast<AThirdPersonMPCharacter>(OtherActor);

	if (mCharacter == nullptr){
	
		return;
	}

	// If not carrying objective play sound
	if (!mCharacter->bIsCarryingObjective) {
	
		// All are static voids in UGameplayStatics
		// All are static !!!
		UGameplayStatics::PlaySound2D(this, ObjectiveMissingSound);
	

	} else{
	
		// If carrying objective

		UE_LOG(LogTemp, Warning, TEXT("OverlapWithEZone !!!"));

		// GetAuthGameMode() is only valid when it is called on the server
		// If we were playing multiplayer this will not exist on the client
		// And will return null

		AThirdPersonMPGameMode* gMode = Cast<AThirdPersonMPGameMode>(GetWorld()->GetAuthGameMode());


		// So on the client this check would get failed
		// So it never calls complete mission on the client.
		if (gMode) {

			// Disables input and 
			// Also call OnMissionCompleted()
			gMode->CompleteMission(mCharacter);
		}
			
	}

}

////////////////////////////////////////////////////////// GAME MODE 
--------------------------------------------------------------------


.h
-----------------------

#include "CoreMinimal.h"
#include "GameFramework/GameModeBase.h"
#include "ThirdPersonMPGameMode.generated.h"


// Game mode only run on the server
// We cant event even call RPC here from the client as 
// Once again Game mode doesnt even exist on the client

UCLASS(minimalapi)
class AThirdPersonMPGameMode : public AGameModeBase {

	GENERATED_BODY()

public:
	AThirdPersonMPGameMode();

	// Spectating BP Actor Class setting
	// Set as a Subclass of BP AActor
	UPROPERTY(EditDefaultsOnly, Category = "Spectating")
	TSubclassOf<AActor> SpectatingViewPointClass;

	void CompleteMission(APawn* InstigatorPawn);

	// Expose this BP Implementable event
	//UFUNCTION(BlueprintImplementableEvent, Category = "GameMode")
	//void OnMissionCompleted(APawn* IntigatorPawn);
};


.cpp 
----------------------------------------


#include "ThirdPersonMPGameMode.h"
#include "ThirdPersonMPCharacter.h"
#include "UObject/ConstructorHelpers.h"

#include"Kismet/GameplayStatics.h"

#include "ThirdPersonMPGameState.h"

AThirdPersonMPGameMode::AThirdPersonMPGameMode() {

	// set default pawn class to our Blueprinted character
	static ConstructorHelpers::FClassFinder<APawn> PlayerPawnBPClass(TEXT("/Game/ThirdPersonCPP/Blueprints/ThirdPersonCharacter"));
	if (PlayerPawnBPClass.Class != NULL){

		DefaultPawnClass = PlayerPawnBPClass.Class;
	}


	GameStateClass = AThirdPersonMPGameState::StaticClass();
}

// Gameover stuff is done in the Gamemode
// Getting which pawn entered the eZone if we want to set the score for them
void AThirdPersonMPGameMode::CompleteMission(APawn* InstigatorPawn){

	// There is not instance of GameMode on the client
	// Game mode only run on the server
	// So we cant simply replicate game mode as it
	// doesnt even run on the client

	// We cant event even call RPC here from the client as 
	// Once again Game mode doesnt even exist on the client

	// It is done in the Game State class
	// Select Game State Base when creating the c++ class
	// It is a companion class of game mode and can be used to 
	// Replicate variable, functions etc

	// The Pawn is the player who completed the mission
	// So for other players the camera wont blend
	// We want all the pawns cameras to blend to the camera location.
	if (InstigatorPawn) {
	
		// Only gets called on the instigator pawn
		// So only on the pawns on the server.
		// So the client can still move around !!!
		// So this gets moved to Game State class
		// InstigatorPawn->DisableInput(nullptr);

		if (SpectatingViewPointClass) {


			// Since spectatingVP class is subclass of actor
			// Convert from Subclass to AActor.
			TArray<AActor*> ReturnedActors;
			UGameplayStatics::GetAllActorsOfClass(this, SpectatingViewPointClass, ReturnedActors);

			if (ReturnedActors.Num() > 0) {

				AActor* NewViewTarget = ReturnedActors[0];

				// This iterates through all the players controllers and we blend between the 2 cameras
				// We dont check if it is a local controller
				// Since the server is also one of the local controller 
				// It will only work for them
				for (FConstPlayerControllerIterator it = GetWorld()->GetPlayerControllerIterator(); it; it++) {

					//Set to the View Target Location to blend the camera to
					APlayerController* pController = it->Get();//Cast<APlayerController>(InstigatorPawn->GetController());

					// We could pass in the player controller 
					// Which controls the pawn

					// Pawn spawns and gets possessed by the player controller
					if (pController) {

						pController->SetViewTargetWithBlend(NewViewTarget, 0.5f, EViewTargetBlendFunction::VTBlend_Cubic);

					}
				}

			}

		}

	} else {
		UE_LOG(LogTemp, Warning, TEXT("SpectatingVPClass is nullptr !!"));

	}

	// Game Mode alreasy has Game State class
	// Game State class is a static class
	// Dont call variable GameState !!!
	AThirdPersonMPGameState* GState = GetGameState<AThirdPersonMPGameState>();

	if (GState) {
	
		GState->MultiCastOnMissionComplete(InstigatorPawn);
	
	}

	// This function is controller by BP
	// Shows the mission completed UMG Widget
	//OnMissionCompleted(InstigatorPawn);

}


/////////////////////////////////////////////////////////////////////// GAME STATE 


.h
-------------------------------------
#include "CoreMinimal.h"
#include "GameFramework/GameStateBase.h"
#include "ThirdPersonMPGameState.generated.h"


// Game State exists on server as well as on the clients

UCLASS()
class THIRDPERSONMP_API AThirdPersonMPGameState : public AGameStateBase {
	GENERATED_BODY()

public:

	// Set GameState in game settings to ThirdPersonMPGameState

	// When called from the server
	// it gets sent on all clients
	// Including the server
	UFUNCTION(NetMulticast, Reliable)
	void MultiCastOnMissionComplete(APawn* InstigatorPawn);
	
};

.cpp
------------------------------------

#include "ThirdPersonMPGameState.h"
#include "ThirdPersonMPPlayerController.h"

// Now we have to make sire we call this MultiCast function only when we complete the mission.
void AThirdPersonMPGameState::MultiCastOnMissionComplete_Implementation(APawn* InstigatorPawn) {

	// Loop over all the pawns that exist in the level
	// Includes all the enemies
	//for (FConstPawnIterator It = GetWorld()->GetPawnIterator(); It; It++) { 
	//
	//	APawn* Pawn = It->Get();

	//	// Check if the pawn exixts locally
	//	// Remember that even for the player running a listerning server
	//	// They are still locally controlling the pawn
	//	if (Pawn && Pawn->IsLocallyControlled()) {
	//	
	//		Pawn->DisableInput(nullptr);
	//	
	//	}
	//}

	for (FConstPlayerControllerIterator it = GetWorld()->GetPlayerControllerIterator(); it; it++) {
	
	
		// Check if character is locally controlled
		AThirdPersonMPPlayerController* pController = Cast<AThirdPersonMPPlayerController>(it->Get());
		if (pController && pController->IsLocalController()) {
		
			pController->OnMissionCompleted(InstigatorPawn);

			APawn* mPawn = pController->GetPawn();

			if (mPawn) {
			
				mPawn->DisableInput(pController);
			}
		}

	}
}

///////////////////////////////////////////////////////////// PLAYER CONNTROLLER


.h
-----------------------------------
#include "CoreMinimal.h"
#include "GameFramework/PlayerController.h"
#include "ThirdPersonMPPlayerController.generated.h"

// Game Mode - Exists and only runs on the server
// Game State - exists on server as well as on the clients
// Player Controller - 

// Player Controller exists on the server and also on the client
// That owns the player controller


// In case of 2 players
// In the example of a dedicated server

// Pawns exist every where
// Server has 2 pawns and both clients also have 2 pawns

// Player controller, 
// The server has 2 player controllers
// And Each player ONLY has 1 player controller on their own machine

// So we can use it to locally show something on the hud


UCLASS()
class THIRDPERSONMP_API AThirdPersonMPPlayerController : public APlayerController
{
	GENERATED_BODY()

public:

	// Function will be created in BP

	//     In BP of PLayer Controller 
	// 	   Go to BP_GameMode and make sure to set
	// 	   Our new Player Controller, Game Mode, Character
	
	 
	UFUNCTION(BlueprintImplementableEvent, Category = "PlayerController")
	void OnMissionCompleted(APawn* InstigatorPawn);

};


.cpp
--------------------

// Fill out your copyright notice in the Description page of Project Settings.


#include "ThirdPersonMPPlayerController.h"


/////////////////////////////////////////////////////////////////////// Blue Prints

// BP_PLayerController
<img width="1022" height="417" alt="image" src="https://github.com/user-attachments/assets/7c1ee33a-76d8-4dd6-8d08-69ac3f220dfd" />

// BP_HUD
<img width="1145" height="626" alt="image" src="https://github.com/user-attachments/assets/06e2de44-8ace-4b72-a458-3db62d680807" />

//Player Widget
---------------
// Designer
<img width="897" height="591" alt="image" src="https://github.com/user-attachments/assets/1b888836-d866-4902-a003-3bf787b6b115" />

// Objective Text Binding Graph
<img width="1799" height="1000" alt="image" src="https://github.com/user-attachments/assets/f4e83055-5715-4be0-9b6d-f8141c99cc24" />

// Player Health Binding Graph
<img width="2140" height="871" alt="image" src="https://github.com/user-attachments/assets/6c7c2f50-4f9e-413c-bbd3-c3b384e57712" />

// MIssion COmplete Widget
--------------------------
// Designer
<img width="1277" height="669" alt="image" src="https://github.com/user-attachments/assets/3e0a4c52-bbd3-447b-b975-d8ede9b58bc9" />

// MIssion success Text Graph

<img width="2139" height="887" alt="image" src="https://github.com/user-attachments/assets/0d46534c-dd29-4dba-853f-9a8f996c51b5" />




