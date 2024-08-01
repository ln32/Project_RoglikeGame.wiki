Overall
* [ MyInputManager ]()
* [ SceneProcessor ]()
  > <details> <summary> [ SceneProcessor : MainAction ] </summary> 
  > 
  > > [ details 1 ]   
  > > [ details 2 ] 
  </details>

  * [ SceneToSceneFuncSGT ]()
    > <details> <summary> [ SceneProcessor : MainAction ] </summary> 
    > 
    > > [ details 1 ]   
    > > [ details 2 ] 
    </details>

    * [ STS : SceneChangingShader ]() <!--custom ve로 바로 가기-->
    * [ STS : AsyncLoadScene ]() <!--input react display 분리 개요 설명-->

> ***

* [ Inventory ] <details> <summary> details </summary> 
  * [ Inventory : 진입 및 빠져나갈때 데이터겟셋 구현 ]  
  * [ Inventory : blur 구현 ]  
  * [ Inventory : input -> react -> display ]  
</details>

> ***

* [ MapScenario ]()
  > <details> <summary> [ MapScenario: MainAction ] </summary> 
  > 
  > > [ MapScenario : SceneProcessor_Map ]     
  > > [ MapScenario : [ btn bind / light Shading / custom Shaders / reduce batch / Data Ctrl / SceneProcessor_Map ] ]  
  > > [ MapScenario :  -- ]  
  </details>
   
    * [CreateStageScenario]() 

      > <details> <summary> [ CreateStageScenario: MainAction ] </summary> 
      > 
      > > [ CreateStageScenario :  - ]  
      > > [ CreateStageScenario :  -- ]  
  </details>

    * [CreateFloatingNode]() 

      > <details> <summary> [ CreateFloatingNode : MainAction ] </summary> 
      > 
      > > [ CreateFloatingNode : 정해진 노드 셋 ]
      > > [ CreateFloatingNode : 단계적 데이터 구체화 ]     
      > > [ CreateFloatingNode : combine child 할당 ]     
      > > [ CreateFloatingNode : set total data + get next layer data ]   
      > > [ CreateFloatingNode : set event ]     
  </details>

    * [CreateMapVisual]() 

      > <details> <summary> [ CreateMapVisual : MainAction ] </summary> 
      > 
      > > [ CreateFloatingNode : SetEventPos  ]
      > > [ CreateFloatingNode : NodeScriptPerLevel  ]     
      > > [ CreateFloatingNode : connect road ]     
      > > [ CreateFloatingNode : set siluet, detail ]   
      > > [ CreateFloatingNode : get database ]     
      > > [ CreateFloatingNode : place bgobj ] 
  </details>

***
* [ Scene_Camp ]()
  >
  > <details> <summary> [ CampScenario: MainAction ] </summary> 
  > 
  > > [ CampScenario : SceneProcessor_Camp ]     
  > > [ CampScenario : Cook Sysytem ]  
  > > [ CampScenario : 전용 gui 구현 ]
  </details>

* [ Camp : Ingredient Poker ]()

***

* [ Scene_Camp ]()

  > <details> <summary> [ CampScenario: MainAction ] </summary> 
  > 
  > > [ CampScenario : SceneProcessor_Shop ]     
  > > [ CampScenario : 전용 gui 구현 ]  
  > > [ CampScenario : 구입 및 판매 동전 이펙트 관리(외부링크) ]()  
  </details>

MapScenario [ - ]
* [ MapScenario details ]    
        extra details > [ SceneProcessor_Map / - ]
* [ CreateStageScenario ]
    * [ CS : CreateFloatingNode ]		
        extra details > [ 정해진 노드 셋 / 단계적 데이터 구체화 / combine child 할당 / event Table / set total data + get next layer data / set event ]
    * [ CS : CreateMap_asVisual ]
        extra details > [ SetEventPos / NodeScriptPerLevel / connect road / set siluet, detail / get database / place bgobj ]
***
* [A]() <details> <summary> A </summary> 
  * [B]()
</details>