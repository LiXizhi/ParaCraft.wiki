# Item Dialog
Dialog is a rule item, which is defined by an xml file. Dialog rule is usually associated with an NPC entity. 
When the NPC is clicked, the dialog rule is activated. It will display UI dialog to the user according to the 
internal rules defined, such as whether a given quest is active, accepted or finished, etc. 

There are three types of dialogs: gossips, quests and triggers:
* gossips: a randomly picked dialog will be shown when there is no other options
* quests: one or more quest related dialogs
   * startdialog: dialogs to show to the user, when pre-condition is met, but froms and goals are not met.
   * acceptdialog: dialogs to show to the user has already accepted the quest. 
   * enddialog: dialogs to show to the user, when froms and goals are met, before rule is executed. 
* triggers: one or more dialog that is only triggered when virtual item or precondition is found on the target NPC
            triggers themselves can be used to complete simple one-time tasks.
   * input: virtual items or real items before this trigger can be activated. Item listed will be removed after dialog is shown.
   * dialogs: dialogs to show when this item is triggered. 
   * output: virtual items or real items to be given to the user when the dialog is finished. 

## 对话物品
对话物品被激活时，可以产生可交互的对话框。对话框的内容由XML文件定义， 例如`filename.dialog.xml`文件。 
激活方式：
 * 放到命令方块的背包中，随命令一起激活
 * 放到NPC人物的规则背包中，当用户左键点击时激活。 
 * 拿在手上，按Ctrl+右键强制激活（一般用于调试）。

### `xxx.dialog.xml`文件定义
Dialog文件可以定义多种触发条件，和对应的对话内容。 触发分成3类
* gossip: 随意对话, 
* quests: 任务对话
* trigger: 条件触发
例如：
```html
<!--There are three types of dialogs: gossips, quests and triggers-->
<dialogs>
  <!--gossips dialogs are triggered randomly when no other triggers are available-->
  <gossips>
    <dialog>
      <item>
        <avatar name="test">Mr. Avatar</avatar>
        <content>
          If no buttons are provided, a default one will be used.
        </content>
      </item>
      <item>
        <avatar name="player"></avatar>
        <content>if avatar name is player, it will show current player.</content>
        <buttons>
          <button action="doaccept" >OK. I got it.</button>
        </buttons>
      </item>
    </dialog>
    <dialog>
      <item>
        <content>
          this is a random gossip text 2
        </content>
        <buttons>
          <button action="gotonext">I got it</button>
        </buttons>
      </item>
    </dialog>
  </gossips>
  <!--quest dialog is triggered according to quest's active, accept, finish state.-->
  <quests>
    <!--here we will handle triggers from quest id 1001-->
    <quest id="1001">
      <!--dialogs to show when quest is active, but can not be completed. -->
      <startdialog>
        <item>
          <avatar name="test">Mr. Avatar</avatar>
          <content>
            If no buttons are provided, a default one will be used.
          </content>
        </item>
        <item>
          <avatar name="player"></avatar>
          <content>if avatar name is player, it will show current player.</content>
          <buttons>
            <button action="doaccept" >OK. I got it.</button>
          </buttons>
        </item>
      </startdialog>
      <!--dialogs to show when quest can be completed. -->
      <enddialog>
        <item>
          <avatar></avatar>
          <content>
            congratulations, you have completed the quest so fast
          </content>
          <buttons>
            <button action="dofinished" >you are welcome</button>
          </buttons>
        </item>
      </enddialog>
    </quest>
  </quests>
  <!--triggers are simple quest system. It is simple three phase design: 
  inputs are deleted, dialog is shown and then output is given.-->
  <triggers>
    <trigger>
      <input>
        <!--please note virtual items will be deleted when dialog is confirmed-->
        <virtualitem id="quest1111" value="1" />
      </input>
      <dialog>
        <item>
          <avatar></avatar>
          <content>
            dialog is the first output to show to the user
          </content>
          <buttons>
            <button action="gotonext">OK</button>
          </buttons>
        </item>
      </dialog>
      <output>
        <virtualitem id="quest2222" value="1" />
      </output>
    </trigger>
  </triggers>
</dialogs>
```