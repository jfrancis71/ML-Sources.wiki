Complete training of my scene detector. How well does it work? What is it looking for?

Automatic movie scene aggregator. 4 movies two validation two training. Validation randomly selects one movie, then decide either a random frame from other movie or select one 100 frames further on.
Note for strongly trmporal data, eg following car around track it can learn temporal information ie what happens next. Ie car is in particular position then it is likely to be in another particular position later. Maybe restrict information to a place code bottleneck to emphasise this.

Debug motion detector

Study drosophila lamina

Factor layers, build mapping functions for general 1d functions. Do we need regularised part of cngrad. Why not just another layer? Current approach allows all layers, but maybe layer specific is better approach.

Layer where filter banks are not fully connected. This could modularise the net, and fewer parameters needed. Better learning as a result?

Research convolutional dbn

Siamese network or pairs of frames where one pair is from neighbouring sequence in movie and other pair are from completely different movies.

CIFAR-10. Try a more powerful model (no dropout). Then try same model but different initialisation (model 2). Does it make the same mistakes or different mistakes? Try another even more powerful model (model 3). Does model 1 make same mistakes as model 3?

http://cnnlocalization.csail.mit.edu/Zhou_Learning_Deep_Features_CVPR_2016_paper.pdf
worth a read? Is my salience map at pixel level just too low down. How does this paper
Relate to my salience map?