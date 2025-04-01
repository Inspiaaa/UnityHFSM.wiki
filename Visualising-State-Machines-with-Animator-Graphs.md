# Visualising State Machines with Animator Graphs

Once you have written a state machine in code using UnityHFSM, you can automatically generate an animator controller for it. This allows you to explore its structure visually in the Unity editor, helping other team-members understand the code quickly, or help you debug the behaviour using the live preview feature.

The following tutorial shows you how you can use this feature. The example code is taken from the [Guard AI](https://github.com/Inspiaaa/UnityHFSM/wiki/Advanced-Tutorial:-Guard-AI) tutorial.

## Creating the Animator Graph

1. Import UnityHFSM's visualisation tools:

   ```csharp
   using UnityEngine;
   using UnityHFSM;  // Import UnityHFSM.
   using UnityHFSM.Visualization;  // Import the animator graph feature.
   
   public class GuardAI : MonoBehaviour
   {
       // ...
   }
   ```

2. Generate the animator controller after initialising the state machine:

   ```csharp
   public class GuardAI : MonoBehaviour
   {
       // Declare the finite state machine
       private StateMachine fsm;
   
       // ...
   
       void Start()
       {
           fsm = new StateMachine();
   
           // Initialise the state machine here ...
   
           #if UNITY_EDITOR
           HfsmAnimatorGraph.CreateAnimatorFromStateMachine(
               fsm,
               outputFolderPath: "Assets/DebugAnimators",
               animatorName: "StateMachineAnimatorGraph.controller"
           );
           #endif
       }
   
       // ...
   }
   ```

   Note that if you only intend to use this code in the editor and are going to remove it before building your project, you do not need the `#if ... #endif` preprocessor directives.

3. Run the game: Once you start the game, the code will generate the animator controller and place it in your `Assets` folder at the desired location. By opening it in the editor, you can now view your state machine.

   ![AnimatorController in the Assets folder](https://github.com/user-attachments/assets/66eddac5-08fb-4167-9ccc-6325e26d18a8)

   The initial layout is most likely not ideal, so you may have to re-arrange the states. If you run your project again, which will regenerate the animator file, it will preserve your custom layout.

   ![Initial Layout](https://github.com/user-attachments/assets/9bc6d4d2-dea8-484e-aa79-1747950d366c)

   ![Manual Layout](https://github.com/user-attachments/assets/21080518-bdfb-4015-bcfe-81f4cd93b875)

   By double-clicking on the hexagonal state (`Fight` in this example), you can go down a layer in the hierarchy:

   As you can see, UnityHFSM also visualises the entry state, the exit transitions, and transitions from any for you.

   ![Nested State Machine](https://github.com/user-attachments/assets/7a3f11a4-346b-453f-9581-68bd1a6e87c3)

   By clicking on `(Up) Base Layer` or using the navigation controls at the top of the window, you can return to the root state machine:

   ![Navigating to the root state machine](https://github.com/user-attachments/assets/728b46f4-06a5-4681-8148-ee2686708e04)

## Live Preview

1. In order to view the active state of the state machine in real time, we have to add an animator component to the scene. This animator can be attached to the current game object, or to an independent one. The `Controller` property of the animator should be set to the generated instance from the `Assets` folder.

   In this case, I decided to add it to a separate game object:

   ![Animator in a separate game object](https://github.com/user-attachments/assets/fc3a7c94-8f03-48b1-95aa-6488474dfe69)

   ![Controller property of the Animator](https://github.com/user-attachments/assets/a4e44562-7160-4b35-ba0f-bf9ff02a0e32)

2. Next, we have to make this animator available to our code:

   ```csharp
   public class GuardAI : MonoBehaviour
   {
       // ...
   
       [SerializeField] private Animator fsmAnimator;
   
       // ...
   }
   ```

   In the inspector we can now attach the new animator component:

   ![Inspector](https://github.com/user-attachments/assets/a2dc6b25-464c-4514-a5f3-23bd796e7da0)

3. Finally, we can setup the live preview from code:
   ```csharp
   public class GuardAI2 : MonoBehaviour
   {
       // ...
   
       void Update()
       {
           fsm.OnLogic();
   
           #if UNITY_EDITOR
           HfsmAnimatorGraph.PreviewStateMachineInAnimator(fsm, fsmAnimator);
           #endif
       }
   }
   ```
   By starting the game, selecting the game object with the animator and opening the animator controller from the assets, we can see what the state machine is doing.

   ![Live Preview Animation](https://raw.githubusercontent.com/Inspiaaa/UnityHFSM/d679f37e70eada76f7742a53b3eed03bb6a4dfe3/docs/Images/AnimatorGraphVideo.gif)

---

Using `HfsmAnimatorGraph.PreviewStateMachineInAnimator(...);` works as long as we don't have any naming collisions (states in different places in the hierarchy with the same name). To get an accurate preview when we have a naming collision, we can use the dedicated `IPreviewer` object returned by `HfsmAnimatorGraph.CreateAnimatorFromStateMachine(...)` which stores additional information:

```csharp
public class GuardAI : MonoBehaviour
{
    #if UNITY_EDITOR
    [SerializeField] private Animator fsmAnimator;
    private HfsmAnimatorGraph.IPreviewer animatorPreviewer;  // Keep a reference to the previewer.
    #endif

    void Start()
    {
        #if UNITY_EDITOR
        // The first result component is the AnimatorController which we don't need => ignore.
        (_, animatorPreviewer) = HfsmAnimatorGraph.CreateAnimatorFromStateMachine(fsm);
        #endif
    }

    void Update()
    {
        fsm.OnLogic();

        #if UNITY_EDITOR
        animatorPreviewer.PreviewStateMachineInAnimator(fsmAnimator);
        #endif
    }
}
```
