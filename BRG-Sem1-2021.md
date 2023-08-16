Welcome to the Bayesianz Research Group (BRG) wiki!

A congenial network of folk eager to understand and share Bayesian ideas. 

## Meetings, Semester 1, 2021

Below is the schedule for the upcoming meetings of the BRG research group.
* Time: 2-3pm
* Dates: Wednesday, March - June 2021
* Room: 303-310 

| Date | Presenter| Topic| 
| ------------- | ------------- | ------------- |
| 31 March| Suhasini Subba Rao (TEXAS A&M UNIVERSITY, US) | Reconciling the Gaussian and Whittle Likelihood|
| 28 April| Rohitash Chandra (University of New South Wales, Aus) | Revisiting Bayesian deep learning with advancements in MCMC|
| 12 May| Edward Cripps (The University of Western Australia, Aus) | Climate inference on daily rainfall on the Australian Continent |
| 21 May (2-3pm, MLT1)| Murray Aitkin (The University of Melbourne, Aus) | Statistical Modelling and Machine Learning, and their conflicting philosophical bases|
| 26 May| Yang Ni (TEXAS A&M UNIVERSITY, US) | Consensus Monte Carlo and Variational Algorithms for Bayesian Nonparametric Models |
| 2 June| Chaitanya Joshi (University of Waikato) | On a new class of prior distributions to account for sampling uncertainty |
| 9 June| Jon Wakefield (University of Washington, US) | Small Area Estimation in Low- and Middle-Income Countries |

Subscribe/unsubscribe the BRG emailing list [here](https://list.science.auckland.ac.nz/sympa/subscribe/brg-stat). 

## Free virtual conferences!
#### 2021 World Meeting of the International Society for Bayesian Analysis (28 June - 2 Jul)
https://events.stat.uconn.edu/ISBA2021/

## Seminars

### 9 June 2011, Jon Wakefield

Prof Jon Wakefield is a professor of Statistics and Biostatistics at the University of Washington. Wakefield's research interests include Spatial epidemiology, spatial demography, small area estimation, estimating under-5 mortality in a low and medium income countries context, hierarchical models for survey data, space-time models for infectious disease data, ecological inference for non-infectious and infectious disease data, the links between Bayes and frequentist procedures. https://stat.uw.edu/about-us/people/jon-wakefield

Title: Small Area Estimation in Low- and Middle-Income Countries 

Abstract: The under-five mortality rate (U5MR) is a key barometer of the health of a nation. Unfortunately, many people living in low- and middle-income countries are not covered by civil registration systems. This makes estimation of the U5MR, particularly at the subnational level, difficult. In this talk, I will describe models that have been developed to produce the official United Nations (UN) subnational U5MR estimates in 22 countries. Estimation is based on household surveys, which use stratified, two-stage cluster sampling. I will describe a range of area- and unit-level models and describe the rationale for the modeling we carry out. Data sparsity in time and space is a key challenge, and smoothing models are vital. I will discuss the advantages and disadvantages of discrete and continuous spatial models, in the context of estimation at the scale at which health interventions are made. Other issues that will be touched upon include: design-based versus model-based inference; reproducibility through software availability; and working with the UN to produce estimates. 


### 2 June 2011, Chaitanya Joshi

Dr Chaitanya Joshi is a senior lecturer in the Department of Mathematics and Statistics, University of Waikato. His interests primarily include Computational Bayesian inference, Statistical modelling/Bayesian modelling. https://www.waikato.ac.nz/staff-profiles/people/cjoshi


Title: On a new class of prior distributions to account for sampling uncertainty.

Abstract: We exploit the duality between the prior distribution and the likelihood function to derive a new class of prior distributions. We establish the mathematical properties of this class and the conditions under which ordering can be established for a multi-dimensional parameter space.
This class of priors can be used to account not only for the mis-specification of the prior distributions, but more importantly, to account for the sampling uncertainty (not likelihood). We show how this sensitivity analysis can be performed using a standard MCMC procedure for any model whose likelihood (or functional approximation thereof) is available in a closed form and illustrate using examples. We also discuss how the proposed class is connected to the main ideas behind the approximate Bayesian computation (ABC) class of methods. For this reason, we choose to call the new class of prior distributions as the ABC class of prior distributions. Finally we close by sketching further possible extensions to this work. This is Joint work with Fabrizio Ruggeri.


### 26 May 2011, Yang Ni

Dr Yang Ni is an Assistant Professor in the Department of Statistics, Texas A&M University. His research areas include graphical models (Esp. Causal Structural Learning), Bayesian Nonparametrics, big data computation and machine learning. https://web.stat.tamu.edu/~yni/

Title: Consensus Monte Carlo and Variational Algorithms for Bayesian Nonparametric Models 

Abstract: Dirichlet process mixture model is by far the most commonly used Bayesian nonparametric model. Scaling it up to large datasets is however a long-standing challenge. In this talk, I will present two heuristic parallel computation algorithms (consensus Monte Carlo and consensus variational Bayes) that can scale Dirichlet process mixture model up to almost 1 million data points. Due to the simplicity and embarrassingly parallel nature of the proposed algorithms, they are straightforward to implement and widely applicable beyond Dirichlet process mixture models.  


### 21 May 2011 (2-3pm, MLT1/303-G23), Murray Aitkin

Dr Murray Aitkin [BSc DSc PhD Syd] is a Professorial Fellow in the Department of Psychology, University of Melbourne. He has held chairs of statistics at Lancaster, where he was foundation Director of the Centre for Applied Statistics, and at Newcastle-upon-Tyne and Tel Aviv, and research chairs in Australia and the UK. He has held several visiting research posts at the Educational Testing Service, and has been a senior statistics consultant to the US National Center for Education Statistics since 2000, initially as Chief Statistician for the Education Statistics Services Institute of the American Institutes for Research, and subsequently as an adviser on statistical issues in the National Assessment of Educational Progress. His interests are wide, spanning psychometrics, social and medical statistics, statistical computing and foundational theories of statistical inference
https://researchers.ms.unimelb.edu.au/~maitkin/

Title : Statistical Modelling and Machine Learning, and their conflicting philosophical bases

Abstract : The Data Science/Big Data/Machine Learning era is upon us. Some Statistics departments are morphing into Data Science departments. The new era is focussed on flexibility and innovation, not on models and likelihood. In this process the history of these developments has become obscure.
This talk traces these developments back to the arguments between Fisher and Neyman over the roles of models and likelihood in statistical inference. For many flexible model-free analyses there is a model-based analysis in the background. We illustrate with examples of the bootstrap and smoothing.


### 12 May 2011, Edward Cripps

Dr Edward Cripps is a senior lecturer in the Department of Mathematics and Statistics, University of Western Australia.  His research interests are in Bayesian spatio-temporal analyses, mixture models and the integration of physical and probabilistic models. His primary applications are toward environmental, meteorological and oceanographic processes and their influence on engineering decision making  and  resource management. 
https://research-repository.uwa.edu.au/en/persons/edward-cripps

Title : Climate inference on daily rainfall on the Australian Continent

Abstract : Daily precipitation has an enormous impact on human activity, and the study of how it varies over time and space, and what global indicators influence it, is of paramount importance to Australian agriculture. We analyze over 294 million daily rainfall measurements since 1876, spanning 17,606 sites across continental Australia. The data are also complex containing a large amount of zeros, fat tailed continuous components and many missing values. We propose a Bayesian hierarchical mixture model that accommodates mixed discrete-continuous data and embed spatio-temporal dependencies within a mixture-of- experts framework. A parallel and distributed Markov chain Monte Carlo sampler is developed which scales the model to large data sets. We present examples of posterior inference on the mixture weights, monthly intensity levels, offsite prediction of the effects of climate drivers and long-term rainfall trends across the entire continent. 


### 28 April 2021. Rohitash Chandra 

Dr Rohitash Chandra is a Senior Lecturer in Data Science at the UNSW School of Mathematics and Statistics. Dr Chandra has built a program of research encircling methodologies and applications of artificial intelligence; particularly in areas of Bayesian deep learning, neuro-evolution, Bayesian inference via MCMC, climate extremes, landscape and reef evolution models, and mineral exploration.  Dr Chandra has been developing novel methods for machine learning inspired by neural systems and learning behaviour that include transfer and multi-task learning, with the goal of developing modular deep learning methods. The current focus has been on Bayesian deep learning with a focus on recurrent, convolutional, and graph neural networks, with application to language models involving sentiment analysis and COVID-19. More information: https://research.unsw.edu.au/people/dr-rohitash-chandra

Title :  Revisiting Bayesian deep learning with advancements in MCMC

Abstract : The application of Bayesian inference for deep learning remains limited due to the computational requirements of the Markov Chain Monte Carlo (MCMC) methods. Recent advances in parallel computing and advanced proposal schemes in sampling, such as incorporating gradients has provided the potential for Bayesian deep learning methods to be implemented. Deep learning models, such as convolutional neural networks, have long been applied to image and multi-media tasks, particularly those with structured data. There has also been attention to unstructured data that can be represented via graphs. These types of data are often found in health and medicine, social networks, and research data repositories. Graph convolutional neural networks have recently gained attention in the field of deep learning that takes advantage of graph-based data representation with automatic feature extraction via convolutions.  This seminar provides a roadmap from the inception, implementation to the execution of Bayesian deep learning methods that begin with simple neural networks and extends to deep learning models that feature autoencoders and graph-based convolutional neural works.  It will also feature a discussion on Bayesian recurrent neural networks, including long-short-term memory (LSTM) networks and implementation for Bayesian Transformer networks for language modelling. 


### 31 March 2021. Suhasini Subba Rao

Prof Subba Rao is a professor at Texas A&M University in the Department of Statistics. Her research interest includes time series, nonstationary processes, nonlinear processes, recursive online algorithms, spatio-temporal models.
https://www.stat.tamu.edu/~suhasini/

Title : Reconciling the Gaussian and Whittle Likelihood

Abstract : In time series analysis there is an apparent dichotomy between time and frequency domain methods. The aim in this talk is to draw connections between frequency and time domain methods. Our focus will be on reconciling the Gaussian likelihood and the Whittle likelihood. We derive an exact, interpretable, bound between the Gaussian and Whittle likelihood of a second order stationary time series. The derivation is based on obtaining the transformation which is biorthogonal to the discrete Fourier transform of the time series. Such a transformation yields a new decomposition for the  inverse of a Toeplitz matrix and enables the representation of the Gaussian likelihood within the frequency domain. We show that the difference between the Gaussian and Whittle likelihood is due to the omission of the best linear predictions outside the domain of observation in the periodogram associated with the Whittle likelihood. Based on this result, we obtain an approximation for the difference between the Gaussian and Whittle likelihoods in terms of the best fitting, finite order autoregressive parameters. These approximations are used to define two new frequency domain quasi-likelihood criteria. This is joint work with Junho Yang. 


## Past meetings 
https://github.com/klee61/BRG/wiki/BRG-2020-Sem-2