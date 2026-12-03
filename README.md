# tutorial-distributed-lag-models

We have started following the vignette for the Distributed Non-linear Lag Models (DNLM) pakage, (package here, paper [here](https://www.jstatsoft.org/article/view/v043i08) and vignette [here](https://cran.r-project.org/web/packages/dlnm/vignettes/dlnmTS.pdf))

There's a lot to take in! So here I'm going through each of the key aspects of the anlaysis, with some questions that we'll ask people more experienced than us. Then, we'll reflect on how these models can be used on our own time series data, and where it fits in with other topics of statistics.

## 1. The crossbasis function

This is the key engine of using DNLMs. So there's a lot here. The vingette gives a brief overview of the functions often used. Adding to this, the simplest function to use is a simple lag that is linear where the integers are returned. ie. for a lag of 5 a matrix of nx5 is returned where 'l1' of X_1 to X_n is L_1 to L_n, 'l2' is L_0 to L_(n-1) etc. I decided to make a plot to show this.  

```
using the chicago data and focussing on temp
cb1.temp0 <- crossbasis(chicagoNMMAPS$temp, lag = 5, 
                      argvar = list(fun = "lin"), 
                      arglag = list(fun = "integer"))
tmp0 <- as.data.frame(cbind(time=c(1:ext),temp=chicagoNMMAPS$temp[(1:ext)+n],cb1.temp0[(1:ext)+n,]))
df0 <- pivot_longer(tmp0,cols = names(tmp0)[2:dim(tmp0)[2]], 
                    names_to = "lag", values_to = "values")
p0 <- ggplot(df0,aes(x=time,y=lag,fill=values)) + geom_tile()
```

gives the following plot,

![crossbasis_lag5_simple](figures/crossbasis_lag5_linear.png)

You can see a clear repeat lag pattern. So all good here.

The next option is using a polynomial. We're going to specify a lag of 5, maintaining the linear relationship but including a polynomial with 4 degrees of freedom. See code and plot below,

```
cb1.temp <- crossbasis(chicagoNMMAPS$temp, lag=5, argvar=list(fun="lin"),
arglag=list(fun="poly",degree=4))
tmp1 <- as.data.frame(cbind(time=c(1:ext),temp=chicagoNMMAPS$temp[(1:ext)+n],cb1.temp[(1:ext)+n,]))
df1 <- pivot_longer(tmp1,cols = names(tmp1)[2:dim(tmp1)[2]], 
                    names_to = "lag", values_to = "values")
ggplot(df1,aes(x=time,y=lag,fill=values)) + geom_tile()
```

![crossbasis_lag5_poly](figures/crossbasis_lag5_poly.png)

So we can see that it looks quite different (and note same colour scheme is used but higher values). For 'l1' it is the sum of the lags, ie sum(X_t to X_(t-5)). But what is happening for the further lags isn't clear to me.

Another option (used in the tutorial) is strata. This is described "Thedelayed eect of temperature are defined by two lag strata (0 and 1-3), assuming the effects as constant within each stratum."

```
cb2.temp <- crossbasis(chicagoNMMAPS$temp, lag=5, argvar=list(df=5),
arglag=list(fun="strata",breaks=1))
tmp2 <- as.data.frame(cbind(time=c(1:ext),temp=chicagoNMMAPS$temp[(1:ext)+n],cb2.temp[(1:ext)+n,]))
df2 <- pivot_longer(tmp2,cols = names(tmp2)[2:dim(tmp2)[2]], 
                    names_to = "lag", values_to = "values")
p1 <- ggplot(df2,aes(x=time,y=lag,fill=values)) + geom_tile()
```

![crossbasis_lag5_strata](figures/crossbasis_lag5_strata.png)

And...I am further lost! 

**Questions to ask,**
1. What is the polynomial specification doing? How should this be interpreted?

	*Having the answer here would be great!*
2. What is the strata specification doing? How should this be interpreted?

	*Having the answer here would be great!*
3. What guidance is there on deciding which crossbasis specification to choose? The simple one seems easiest to intepret, but the others must exist for a reason...

	*Having the answer here would be great!*

## 2. Interpreting a fitted model

Next...
