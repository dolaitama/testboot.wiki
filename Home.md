


# 1.sql配置
    sql语句配置按照正常sql语句编写，需要注意的有两点：
## （1）条件查询语句以“where 1=1”开头
## （2）排序用“#”包裹，如：#order by#（无排序）、# order by id desc #（按id倒序）
    例：
        select count(*) from tf_c_trade where 1=1 and id in (1,2,3) group by agency_id #order by agency_id asc #

# 2.条件配置
## （1）操作按钮按下面格式编写
        <a class="easyui-linkbutton" iconCls="#icon-add#" plain="true" 
href="javascript:createDialogIdenty('#dialogId#','#title#','#url#',#width#,#height#)">#text#</a>
### 注：创建对话框方法有createDialogIdenty(id,title,url,width,height,lock)（创建固定大小对话框）createMaxDialogIdenty(id,title,url,lock)（创建全屏对话框），所有方法最后一个参数“lock”均为控制是否有蒙层，默认为true
## （2）每个条件查询由
        #contener#
        <input>......或者<select>......
        #/contener#
        组成
## （3）“input”或“select”元素中的“sql”属性规定了拼接在where中的语句
如：sql=“a.id='#areaname#”，其中”#“中包裹的名称为当前元素的”name“属性值
## （4）“input”元素中的“defaultDate“属性规定了input框中默认的日期
如：defaultDate=”-1“，则input的默认日期为当前日期的前一天
## （5）“select”元素中的“option”有两种定义方式：
### a.从数据库加载：
定义“select”元素中的“optionSql”属性，sql语句格式为“select xxx as id，yyy as name from table where query”
### b.直接编写option：
编写方式和正常option一致
## （6）“select“元素中的”headName“属性规定了从数据库加载option时第一个选项的text值
## （7）“select“元素中的”headValue“属性规定了从数据库加载option时第一个选项的value值
## （8）“select“元素中的”defaultValue“属性规定了从数据库加载option时默认选中的option
# 3.列表配置（表单）
## （1）表头中的“exp”属性规定了导出内容
“true”为导出，“false”为不导出，项目配置文件（app.properties中参数“th_exp_default”决定表头中没有配置exp属性的默认值）
## （2）其他与正常编写easyUI table一致
# 4.option定义（图表）
echart图表option定义
# 5.option设置（图表）
处理sql语句查询到的数据集并放入option合适位置
# 6.js配置
    与正常编写js一致
    
## 注：表格需根据列值来改变背景色，可用类似以下js来操作
$("#tbgrid").datagrid({   
    rowStyler:function(index,row){   
        if (row.state==0){   
            return 'background-color:#FFC8B4;';   
        }   
    }   
});
