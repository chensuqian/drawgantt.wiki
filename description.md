## data entity 
the gantt data contain multiple level data, the datatype has three kind,it's Stage,StageItem,Task.the Stage is first level data,the StageItem is second level data,the Task is third level data,and the every level Task data maybe contains sub task.
## data relation 
the relation is only exist in task data.the relation express the task data should to do after the other task.it's a array,it's mean every task maybe has multiple front task.
## data structure
the data structure is tree list.
## draw result
![gantt result](https://github.com/chensuqian/drawgantt/blob/master/DrawGantt.Test/images/gantt.jpg)