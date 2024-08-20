***

<details> <summary> Overall  </summary>

* [ MyInputManager ](https://github.com/ln32/Project_RoglikeGame/wiki/MyInputManager) <!-- input react display 분리 -->

* [ Drag Drop Sysytem](https://github.com/ln32/Project_RoglikeGame/wiki/DragDropSystem)
  
  >   > <details> <summary> [ List up ] </summary> 
  >   > 
  >   > * Interface iDragDropObject ( = DDO )
  >   > * Interface iResponseByDrop ( = RDB )
  >   > * Interface iInvenSlot ( = DDO && RDB )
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

* [ SceneProcessor ](https://github.com/ln32/Project_RoglikeGame/wiki/SceneProcessor)
  
  >   > <details> <summary> [ List up ] </summary> 
  >   > 
  >   > * Arrive Scene ( = on init )
  >   > * Exit Scene ( = on destory )
  >   > * Inven Set ( = on Arrive & Exit )
  >   > </details>
  > 
  > * [ SceneToSceneFuncSGT ](https://github.com/ln32/Project_RoglikeGame/wiki/SceneToSceneFuncSGT)
  >   
  >   >   > <details> <summary> [ List up ] </summary> 
  >   >   > 
  >   >   > * Play Arrive Shader 
  >   >   > * Play Exit Shader 
  >   >   > </details>
  >   >  
  >   >   * [ Custom Shader : Scene Change ](https://github.com/ln32/Custom-Visual-Effect)


</details>

> ***

<details> <summary> MapScenario </summary>

* [ MapScenario ](https://github.com/ln32/Project_RoglikeGame/wiki/MapScenario )

  >   > <details> <summary> [ List up ] </summary> 
  >   >  
  >   > * [ SceneProcessor_Map ]   
  >   > * [ Btn bind ]    <!-- over event 관리 -->
  >   > * [ Light Shading ] 
  >   > * [ Data Ctrl ]
  >   > * [ Reduce Batch ] 
  >   > * [ Custom Shader : CustomVoronoi ](https://github.com/ln32/Custom-Visual-Effect)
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

  > * Load GUI & Upload with Item Data
  > * Blur Background Texture
  > * RBD : Equip Slot
  > * RBD : Consume Item
  > </details>

</details>

> ***

<details> <summary> Scene_Camp </summary>

* [ CampScenario ](https://github.com/ln32/Project_RoglikeGame/wiki/CampScenario )

  >    
  >    > <details> <summary> [ List up ] </summary> 
  >    > 
  >    > * SceneProcessor_Camp
  >    > * Cook Sysytem
  >    > * RBD : Ingredient Slot
  >    > </details>
  >  
  >  * [ Camp : Ingredient Poker ]()
  >   
  >   > <details> <summary> [ List up ] </summary> 
  >   >  
  >   > * Event : Add Ingredient Item  
  >   > * Event : Reset
  >   > * Event : Cook Func
  >   > </details>

</details>

> ***

<details> <summary> Scene_Shop </summary>

* [ ShopScenario ](https://github.com/ln32/Project_RoglikeGame/wiki/ShopScenario )

  > <details> <summary> [ List up ] </summary> 
  > 
  > > * SceneProcessor_Shop   
  > > * RBD : ItemInfo 
  > > * [ Custom Particle: PopGainEffect ](https://github.com/ln32/Custom-Visual-Effect)
  > </details>

</details>

***