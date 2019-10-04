### #heat map for non-sequential x axis
#you input each color for the gradient
`ggplot(failsdata, aes(S5.Pass.Fail, Pass.Fail, fill=YOB))+`
  `geom_tile()+`
  `scale_fill_manual(values=c("red","red3","red4","orangered","orangered3",`
                             `"peru","tan1","orange","darkseagreen4",`
                             `"darkseagreen","cadetblue3","deepskyblue","cornflowerblue","blue"))`
                            
### #heat map for sequential x axis
#you set high and low colors and R creates a gradient. 

`ggplot(omitted, aes(S5.Pass.Fail, Pass.Fail, fill=YOB))+`
  `geom_tile()+`
  `scale_fill_gradient(low="blueviolet", high="green")`

### #Heat Map, R picks colors based on YOB (fill)
`ggplot(data=failsdata, aes(x=Pass.Fail, y=S5.Pass.Fail))+`
  `geom_tile(aes(fill=YOB), high="red", low="green")`
  
### #scatter plot, R picks color based on YOB (fill)
`ggplot(omitted, aes(y=S5.Pass.Fail, x=Pass.Fail, fill=YOB))+`
  `geom_point(aes(color=YOB))`

### #scatter plot - if Error: A continuous variable can not be mapped to shape
`ggplot(omitted, aes(y=S5.Pass.Fail, x=Pass.Fail, fill=YOB))+`
  `geom_point(aes(color=YOB, size=3, shape=18))+`
  `scale_shape_identity()`

### #plot with Title, X, and Y axis labels
`ggplot(omitted, aes(y=S5.Pass.Fail, x=Pass.Fail, fill=YOB))+`
  `geom_point(aes(color=YOB, size=3, shape=18))+`
  `scale_shape_identity()+`
  `**ggtitle**("Chip v S5 Pass/Fail + YOB")+`
  `**xlab**("Chip Pass or Fail")+`
  `**ylab**("S5 # of failures per sample")`


### #barplot that is "dodged" (paired) and stacked 
#color="white" is what "stacks" it
#position="dodge" is what pairs it
`ggplot(omitted, aes(y=S5.Pass.Fail, x=YOB, fill=Pass.Fail))+`
  `geom_bar(stat="identity", **color="white"**, **position="dodge"**)`
#**stat="identity"** makes this work for whatever reason. Someone please fix this answer

### #same as above, but with the x axis split into separate charts
`ggplot(omitted, aes(y=S5.Pass.Fail, x=YOB, fill=Pass.Fail))+`
  `geom_bar(stat="identity", color="white", position="dodge")+`
  `**facet_wrap(~YOB)**`