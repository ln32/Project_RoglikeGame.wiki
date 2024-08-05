***

<details> <summary> Overall  </summary>

* [ MyInputManager ](https://github.com/ln32/Project_RoglikeGame/wiki/MyInputManager) <!-- input react display 분리 -->

* [ SceneProcessor ](https://github.com/ln32/Project_RoglikeGame/wiki/SceneProcessor)
  
  >   > <details> <summary> [ List up ] </summary> 
  >   > 
  >   > * Arrive Scene ( = on init )
  >   > * Exit Scene ( = on destory )
  >   > </details>
  > 
  > * [ SceneToSceneFuncSGT ](https://github.com/ln32/Project_RoglikeGame/wiki/SceneToSceneFuncSGT)
  >   
  >   >   > <details> <summary> [ List up ] </summary> 
  >   >   > 
  >   >   > * [ Play ArriveShader ]   
  >   >   > * [ Play ExitShader with Async Loading ] 
  >   >   > </details>
  >   > 
  >   >   * [ Scene Shifting Shader ]() <!--custom ve로 바로 가기-->

* [ Drag Drop Sysytem](https://github.com/ln32/Project_RoglikeGame/wiki/DragDropSystem)
  
  >   > <details> <summary> [ List up ] </summary> 
  >   > 
  >   > * Interface iDragDropObject ( = DDO )
  >   > * Interface iResponseByDrop ( = RDB )
  >   > * Interface iInvenSlot
  >   > * Interface iRDB_DDO_Manager ( = RDM )
  >   >
  >   >    > 
  >   >    >   * RDM : Event_Swap Item
  >   >    >   * RDM : Event_Enhance Item
  >   >    >   * RDM : Event_Equip Item
  >   >    >   * RDM : Event_Spend Item
  >   >    >   * RDM : Event_Consume Item
  >   >    >   * RDM : Event_Consume Item
  >   > </details>


</details>

> ***

<details> <summary> MapScenario </summary>

* [ MapScenario ]()

  >   > <details> <summary> [ List up ] </summary> 
  >   >  
  >   > * [ SceneProcessor_Map ]   
  >   > * [ Btn bind ]    <!-- over event 관리 -->
  >   > * [ Light Shading ] 
  >   > * [ Data Ctrl ]
  >   > * [ Reduce Batch ] 
  >   > * [ Custom Shaders ] 
  >   > </details>
  >  
  > 
  > * [ CreateStageScenario ]()
  > 
  >   >   > <details> <summary> [ List up ] </summary> 
  >   >   > 
  >   >   > * Class TouchableNode
  >   >   > * Class EventNodeDataToPlace 
  >   >   > * New & Load Game
  >   >   > * ProgressMap
  >   >   > * [ Cs details 2 ] 
  >   >   > </details>
  >   >   
  >   > 
  >   > * [ CreateFloatingNode ]() <!--  -->
  >   >   
  >   >   >   <details> <summary> [ List up ] </summary> 
  >   >   >   
  >   >   >   * Build Foundation Data totally
  >   >   >   * Build Detailed Data
  >   >   >   * Get Stem Data  
  >   >   >   * Get Leaf Data  


  >   >   >   </details>
  >   >   
  >   > * [ CreateMapVisual ]() <!--custom ve로 바로 가기-->
  >   >   
  >   >   >   <details> <summary> [ List up ] </summary> 
  >   >   >   
  >   >   >   * Set Event Pos
  >   >   >   * Connect Road  
  >   >   >   * Set node to detailed
  >   >   >   * Instantiate Siluet Node
  >   >   >   </details>
  >   >   

</details>

> ***

<details> <summary> Inventory </summary>

* [ Inventory ]()

  > <details> <summary> [ List up ] </summary> 
  >  

  > * Load GUI & Upload with Item Data
  > * Blur Background Texture
  > </details>

</details>

> ***

<details> <summary> Scene_Camp </summary>

* [ CampScenario ]()

  >    
  >    > <details> <summary> [ List up ] </summary> 
  >    > 
  >    > * [ SceneProcessor_Camp ]   
  >    > * [ Cook Sysytem ] 
  >    > * [ RBD : Ingredient Slot ] 
  >    > </details>
  >  
  >  * [ Camp : Ingredient Poker ]()
  >   
  >   > <details> <summary> [ List up ] </summary> 
  >   >  
  >   > * [ SceneProcessor_Map ]   
  >   > * [ Btn bind ]    <!-- over event 관리 -->
  >   > * [ Light Shading ] 
  >   > * [ Data Ctrl ]
  >   > * [ Reduce Batch ] 
  >   > * [ Custom Shaders ] 
  >   > </details>

</details>

> ***

<details> <summary> Scene_Shop </summary>

* [ Scene_Shop ]()

  > <details> <summary> [ List up ] </summary> 
  > 
  > > [ SceneProcessor_Shop ]     
  > > [ 전용 gui 구현 ]  
  > > [ 구입 및 판매 동전 이펙트 관리(외부링크) ]()  
  > </details>

</details>

***