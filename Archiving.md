#Archiving

## Table of contents:  
1. [Introduction](https://github.com/DannyWeitekamp/CMS_SURF_2016/wiki/Parsing-Root-Data#introduction)
2. [Examples](https://github.com/DannyWeitekamp/CMS_SURF_2016/wiki/Parsing-Root-Data#examples)

##Introduction:
Have you ever trained a neutral network, tweaked one little thing and then wished that you still had the results from your previous run? Then you might consider archiving everything you do in Keras with CMS_SURF_2016.utils.archiving. Archiving is a great way to speed up your workflow. Instead of running one network or a series of networks and then dedicating an iPython notebook or script to the results, you can quickly iterate in one notebook or script and everything that you do will be stored -- the model architecture, best weights, training history, compilation parameters, fit parameters, preprocessing procedures, etc. Then all of this information can be easily searched for in your archive.

##Examples:
We start our new workflow as usual. We build our neural network model, with the added requirement that we name all of our layers explicitly. If we don't name them explicitly then the model will not be properly hashed. Warning: if you don't explicitly name your models you run the risk of rerunning the same thing multiple times. 

```python
%matplotlib inline
import sys, os
if __package__ is None:
	import sys, os
	sys.path.append(os.path.realpath("/data/shared/Software/"))
from CMS_SURF_2016.utils.archiving import PreprocessingProcedure, KerasTrial, get_all_preprocessing, get_all_trials
from CMS_SURF_2016.utils.metrics import plot_history
from keras.models import Sequential, Model
from keras.layers import Dense, Flatten, Reshape, Activation, Dropout, Convolution2D, Merge, Input
from keras.callbacks import EarlyStopping
from keras.utils.np_utils import to_categorical
import numpy as np


class LayerNamer:
    def __init__(self):
        self.i = 0
    def get(self,name='layer'):
        self.i += 1
        return str(name) + '_' + str(self.i)

namer = LayerNamer()

trial_dir = 'MyTrialDir/'

#Define callback
earlystopping = EarlyStopping(patience=10, verbose=1)

#Warning it's important to name all of your layers otherwise the hashing won't work

#Make two input branches
left_branch = Sequential()
left_branch.add(Dense(32, input_dim=784, name=namer.get('dense')))
right_branch = Sequential()
right_branch.add(Dense(32, input_dim=784, name=namer.get('dense')))
merged = Merge([left_branch, right_branch], mode='concat', name=namer.get('merge'))

#Make two layer dense model
model = Sequential()
model.add(merged)
model.add(Dense(10, activation='softmax', name=namer.get('dense')))
model.add(Dense(10, activation='softmax', name=namer.get('dense')))
```
To keep track of absolutely everything we need to wrap our Keras code in a KerasTrial so that everything that we input can be saved and cryptographically hashed for unique identification. Even our preprocessing step needs to be stored. Preprocessing includes grabbing our training data, padding, sorting, truncating, etc. Even if we are only grabbing data — not preprocessing it in any way, we still need some way of keeping track of what data was used in our training. To accomplish this we use the PreprocessingProcedure object, which like the KerasTrial has the ability to archive preprocessed data so that the preprocessing step can be skipped if it has already been computed before. 
```python
#Define a function for our PreprocessingProcedure. Note: it must return X,Y
def myGetXY(thousand, one, b=784, d=10):
	data_1 = np.random.random((thousand, b))
	data_2 = np.random.random((thousand, b))
	labels = np.random.randint(d, size=(thousand, one))
	labels = to_categorical(labels, d)
	X = [data_1, data_2]
	Y = labels
	return X, Y

#Define a list of two preprocessing procedures for the model to be fit on one after the other 
#We include as arguments to PreprocessingProcedure the function that generates our training data its arguments
preprocessing = [PreprocessingProcedure(trial_dir, myGetXY, 1000, 1, b=784, d=10) for i in range(2)]

#Build our KerasTrial object and name it
trial = KerasTrial(trial_dir, name="MyKerasTrial", model=model)
#Set the preprocessing data
trial.setPreprocessing(preprocessing)
#Set the compilation paramters
trial.setCompilation(optimizer='rmsprop',
              loss='categorical_crossentropy',
              metrics=['accuracy']
              )
#Set the fit parameters
trial.setFit(callbacks = [earlystopping], nb_epoch=19, batch_size=32, validation_split=.2)
```
Finally we can execute everything using the parameters that we just set.
```python
#Execute the trial running fitting on each preprocessing procedure in turn 
trial.execute()
print("OK IT FINISHED!")
```
Normally at this point you would be responsible for storing the training history, model and weights. In addition you would have to concoct a naming scheme so that you can get that information back later. With Archiving you don't need to worry about any of that. It is all done automatically.
```python
from keras.utils.visualize_util import plot
from IPython.display import Image, display
#Luckily no information was lost. We can still get the training history for the trial.
history = trial.get_history()
plot_history([('myhistory', history)])

test_pp = PreprocessingProcedure(trial_dir, myGetXY, 1000, 1, b=784, d=10)
test_X, test_Y = test_pp.get_XY()
#And even the model and weights are still intact
model = trial.compile(loadweights=True)
ev = model.evaluate(test_X, test_Y)
loss = ev[0]
accuracy = ev[1]

print('\n')
print("Test_Loss:",loss)
print("Test_Accuracy:",accuracy)

plot(model, to_file='model3.png', show_shapes=True, show_layer_names=False)
display(Image("model3.png"))
```
Output:

<img src="https://github.com/DannyWeitekamp/CMS_SURF_2016/blob/master/docs/WIKI_ARCHIVE_3.png" width="400" height="400" />

<img src="https://github.com/DannyWeitekamp/CMS_SURF_2016/blob/master/docs/WIKI_ARCHIVE_2.png" width="400" height="400" />


```markdown
Preprocessing step '9afe8f1ad512dfae5c2d399cbd25941f7662dc9a' read from archive
1000/1000 [==============================] - 0s     


('Test_Loss:', 2.3032687377929686)
('Test_Accuracy:', 0.11700000000000001)
```
![Model](https://github.com/DannyWeitekamp/CMS_SURF_2016/blob/master/docs/WIKI_ARCHIVE_1.png)
But what if I lose everything and can't regenerate the trial, or what if I just want to get my results back without having to use the code that generated it? Well you can just search through your archive and everything that you've done is all there! 
```python
trials = get_all_trials(trial_dir)
for t in trials:
	t.summary()
	t.remove_from_archive()
trials = get_all_trials(trial_dir)
print("Deleted all trials?:", len(trials) == 0)

pps = get_all_preprocessing(trial_dir)
for p in pps:
	p.summary()
	p.remove_from_archive()

pps = get_all_preprocessing(trial_dir)
print("Deleted all preprocessing?:", len(pps) == 0)
```
Output:
```markdown
--------------------------------------------------
TRIAL SUMMARY (b5e19d2b2e3afc6be320c1e41bd69f548933d86e)
    Index_Info:
        val_acc = 0.145, name = MyKerasTrial
    Preprocessing:
        __main__.myGetXY(1000,1,b=784,d=10), __main__.myGetXY(1000,1,b=784,d=10)
    Compilation:
        optimizer=rmsprop, loss=categorical_crossentropy, metrics=[u'accuracy']
    Fit:
        batch_size=32, nb_epoch=19, callbacks=[{u'patience': 10, u'verbose': 1, u'type': u'EarlyStopping', u'mode': u'auto', u'monitor': u'val_loss'}], validation_split=0.2, shuffle=True
--------------------------------------------------
('Deleted all trials?:', True)
--------------------------------------------------
PreprocessingProcedure ('9afe8f1ad512dfae5c2d399cbd25941f7662dc9a')
    __main__.myGetXY(1000,1,b=784,d=10)
--------------------------------------------------
('Deleted all preprocessing?:', True)
```