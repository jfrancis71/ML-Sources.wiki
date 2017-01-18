Complete training of my scene detector. How well does it work? What is it looking for?

Automatic movie scene aggregator. 4 movies two validation two training. Validation randomly selects one movie, then decide either a random frame from other movie or select one 100 frames further on.
Note for strongly trmporal data, eg following car around track it can learn temporal information ie what happens next. Ie car is in particular position then it is likely to be in another particular position later. Maybe restrict information to a place code bottleneck to emphasise this. Weaknesses are it won't do well on SLAM where there are periods of no good location landmarks, you'd need some sort of a memory system to be able to handle this.

Debug motion detector

Study drosophila lamina

Factor layers, build mapping functions for general 1d functions. Do we need regularised part of cngrad. Why not just another layer? Current approach allows all layers, but maybe layer specific is better approach.

Layer where filter banks are not fully connected. This could modularise the net, and fewer parameters needed. Better learning as a result?

Research convolutional dbn. Why does it fail? Doesn't scale? No one is using them,... why?

Still feel there is some mileage in some sort of unsupervised learning system. STDP??? My kurtosis based system is ok, but not great. Need a way to regularise weights. Also it might end up learning overly specific detectors, i.e. focussing specifically on learning exactly one patch, this has high kurtosis, but isn't that useful. But something along these lines along with max pooling operations (to stop feature detectors becoming overly specific so they can fire in response to a certain class of features).

Siamese network or pairs of frames where one pair is from neighbouring sequence in movie and other pair are from completely different movies. Related have a roll with two separate sequences of images. Can one part of image be used to predict other part? This is really unsupervised as no labels given. Use regularised to stop trivial solution, eg for reals use -variance. Is their equivelant for binary? Will the learning signal just be too weak?

CIFAR-10. Try a more powerful model (no dropout). Then try same model but different initialisation (model 2). Does it make the same mistakes or different mistakes? Try another even more powerful model (model 3). Does model 1 make same mistakes as model 3?

http://cnnlocalization.csail.mit.edu/Zhou_Learning_Deep_Features_CVPR_2016_paper.pdf
worth a read? Is my salience map at pixel level just too low down. How does this paper
Relate to my salience map?

Hinton paper on sparse distributed codes and geographical coding. Try out the 2D version, maybe can encode geometrical transformations? Has a 1/3 reduction code (if I remember correctly). I believe (correctly?) that it will be exponential in number of on bits. Could always try a deep learning solution and see if it comes up with something.