# generic用法

以Combobox数据源为例， 数据源类型为`Array<T>`, labelFiled属性可设置为  `typeof T`, 例子：   

    class Select<T>{   
      mLabelFiled:keyof T = null;
      mSelectIndex:number = -1;
      mData:Array<T>;   

      constructor(public $container:JQuery){
      }   

      set dataProvider(data:Array<T>){
        this.mData = data;
      }

      set selectedIndex(index:number){
        let text:any = '';
        text = this.mData[index][this.mLabelFiled];
        $('#select_showtext').html(text);
      }   

    }