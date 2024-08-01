Overall
* [ MyInputManager ]
* [ SceneProcessor ]
  * [ SceneToSceneFuncSGT ]
    * [ SceneToSceneFuncSGT details ] 		[ just flow text ]
    * [ STS : SceneChangingShader ] 		[ custom ve로 바로 가기 ]
    * [ STS : AsyncLoadScene ] 		 	[ input react display 분리 ]

[ Inventory ] 					[ 진입 및 빠져나갈때 데이터겟셋 구현, blur 구현, input -> react -> display ]

MapScenario [ - ]
* [ MapScenario details ]    extra details > [ SceneProcessor_Map / - ]
* [ CreateStageScenario ]
    * [ CS : CreateFloatingNode ]		[ 뻔한 초식의 시작과 끝 구현 / 단계적 데이터 구체 / combine으로 child 결정 및 할당 / event Table / set total data + get next layer data / set event ]
    * [ CS : CreateMap_asVisual ]		[ SetEventPos / NodeScriptPerLevel / connect road / set siluet, detail / get database / place bgobj ]


Scene_Camp [ - ]
   details > [ btn bind / light Shading / custom Shaders / reduce batch / Data Ctrl ]
* [ SceneProcessor_Map ]			[ - ]
* [ 포커시스템 ]

Scene_Shop [ 전용 guis들, 버튼들,  ]

[Link Text](StartPage)