***

<details> <summary> Overall  </summary>

  > * [ MyInputManager ]()
  >
  > * [ SceneProcessor ]()
  >   
  >   >   > <details> <summary> [ SceneProcessor : MainAction ] </summary> 
  >   >   > 
  >   >   > * [ details 1 ]   
  >   >   > * [ details 2 ] 
  >   >   > </details>
  >   > 
  >   > * [ SceneToSceneFuncSGT ]()
  >   >   
  >   >   >   > <details> <summary> [ SceneToSceneFuncSGT : MainAction ] </summary> 
  >   >   >   > 
  >   >   >   > * [ details 1 ]   
  >   >   >   > * [ details 2 ] 
  >   >   >   > </details>
  >   >   > 
  >   >   >   * [ SceneChangingShader ]() <!--custom ve로 바로 가기-->
  >   >   >   * [ AsyncLoadScene ]() <!--input react display 분리 개요 설명-->

</details>

> ***

<details> <summary> MapScenario </summary>

* [ MapScenario ]()

  >   > <details> <summary> [ MapScenario : MainAction ] </summary> 
  >   >  
  >   > * [ SceneProcessor_Map ]   
  >   > * [ btn bind ]   
  >   > * [ light Shading ] 
  >   > * [ Data Ctrl ] 
  >   > * [ reduce batch ] 
  >   > * [ custom Shaders ] 
  >   > </details>
  >  
  > 
  > * [ CreateStageScenario ]()
  > 
  >   >   > <details> <summary> [ CreateStageScenario : MainAction ] </summary> 
  >   >   > 
  >   >   > * [ CreateStageScenario details 1 ]   
  >   >   > * [ CreateStageScenario details 2 ] 
  >   >   > </details>
  >   > 
  >   > * [ CreateStageScenario : CreateFloatingNode ]() <!--custom ve로 바로 가기-->
  >   >   
  >   >   >   <details> <summary> [ CreateFloatingNode : MainAction ] </summary> 
  >   >   >   
  >   >   >   * [ SetEventPos ]   
  >   >   >   * [ NodeScriptPerLevel ]   
  >   >   >   * [ connect road ]   
  >   >   >   * [ set siluet, detail ]   
  >   >   >   * [ get database ]   
  >   >   >   </details>
  >   >   
  >   > * [ CreateStageScenario : CreateMapVisual ]() <!--custom ve로 바로 가기-->
  >   >   
  >   >   >   <details> <summary> [ CreateMapVisual : MainAction ] </summary> 
  >   >   >   
  >   >   >   * [ 정해진 노드 셋 ]
  >   >   >   * [ 단계적 데이터 구체화 ]     
  >   >   >   * [ combine child 할당 ]     
  >   >   >   * [ set total data + get next layer data ]   
  >   >   >   * [ set event ]    
  >   >   >   </details>
  >   >   

</details>

> ***

<details> <summary> Inventory </summary>

  > * [ Inventory ]()
  >
  >   > <details> <summary> [ Inventory : MainAction ] </summary> 
  >   >  
  >   > * [ 진입 및 빠져나갈때 데이터겟셋 구현 ]  
  >   > * [ input -> react -> display ] 
  >   > * [ blur 구현 ] 
  >   > </details>

</details>

> ***

<details> <summary> Scene_Shop rio </summary>

* [ CampScenario ]()

  >    
  >    > <details> <summary> [ CampScenario : MainAction ] </summary> 
  >    > 
  >    > * [ SceneProcessor_Camp ]   
  >    > * [ Cook Sysyte ] 
  >    > * [ 전용 gui 구현 ] 
  >    > </details>
  >  
  >  * [ Camp : Ingredient Poker ]()

</details>

> ***

<details> <summary> Scene_Shop </summary>

* [ Scene_Shop ]()

  > <details> <summary> [ ShopScenario : MainAction ] </summary> 
  > 
  > > [ SceneProcessor_Shop ]     
  > > [ 전용 gui 구현 ]  
  > > [ 구입 및 판매 동전 이펙트 관리(외부링크) ]()  
  > </details>

</details>

***