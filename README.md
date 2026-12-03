# tutorial-distributed-lag-models

We have started following the vignette for the Distributed Non-linear Lag Models (DNLM) pakage, (package here, paper [here](https://www.jstatsoft.org/article/view/v043i08) and vignette [here](https://cran.r-project.org/web/packages/dlnm/vignettes/dlnmTS.pdf))

There's a lot to take in! So here I'm going through each of the key aspects of the anlaysis, with some questions that we'll ask people more experienced than us. Then, we'll reflect on how these models can be used on our own time series data, and where it fits in with other topics of statistics.

## 1. The crossbasis function

This is the key engine of using DNLMs. So there's a lot here. The vingette gives a wbrief overview of the functions often used. Adding to this, the simplest function to use is a simple lag that is linear where the integers are returned. ie. for a lag of 5 a matrix of nx5 is returned where 'l1' of X_1 to X_n is L_1 to L_n, 'l2' is L_0 to L_(n-1) etc. I decided to make a plot to show this.  

`using the chicago data and focussing on temp
cb1.temp0 <- crossbasis(chicagoNMMAPS$temp, lag = 5, 
                      argvar = list(fun = "lin"), 
                      arglag = list(fun = "integer"))
# simple # plot using tiles
tmp0 <- as.data.frame(cbind(time=c(1:ext),temp=chicagoNMMAPS$temp[(1:ext)+n],cb1.temp0[(1:ext)+n,]))
df0 <- pivot_longer(tmp0,cols = names(tmp0)[2:dim(tmp0)[2]], 
                    names_to = "lag", values_to = "values")
p0 <- ggplot(df0,aes(x=time,y=lag,fill=values)) + geom_tile()`

gives the following plot,

![crossbasis_lag5_simple](figures/crossbasis_lag5_linear.png)