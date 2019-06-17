## Prerequisites:
1. Pycharm
2. Local MongoDB (How to install MongoDB locally: [Click here](https://www.youtube.com/watch?v=FwMwO8pXfq0))
3. MongoDB Compass Community, which is sophisticated GUI to better visualization of DB data. (Can be installed while installing local MongoDB)

## Steps to be followed to run the code:

1. Clone this _"Compiler"_ repository
2. Install required packages like Keras, numpy, pandas etc.. 
3. Open and kep ready MongoDB Compass Community to view the data stored in the MongoDB.
4. Run  _"modelkb.py"_  file to execute and view the result.
Image
5. Open MongoDB and navigate to _"viprahub>Kerasfitmodels"_ and reload the table to view the stored parameters.

Brief explanation of each file:
1. modelkb.py: 
2. Parser.py: 
3. spam.csv: 


_**Note:**_ Currently we are extracting only "fit" and "fit_generator" parameters using AST and storing them into DB.

**_"fit"_ Parameters:**

1.  x=None
1.  y=None
1.  batch_size=None
1.  epochs=1
1.  verbose=1
1.  callbacks=None
1.  validation_split=0.0
1.  validation_data=None
1.  shuffle=True
1.  class_weight=None
1.  sample_weight=None
1.  initial_epoch=0
1.  steps_per_epoch=None
1.  validation_steps=None
1.  validation_freq=1


**_"fit_generator"_ Parameters:**

1.  generator
1.  steps_per_epoch=None
1.  epochs=1
1.  verbose=1
1.  callbacks=None
1.  validation_data=None
1.  validation_steps=None
1.  validation_freq=1
1.  class_weight=None
1.  max_queue_size=10
1.  workers=1
1.  use_multiprocessing=False
1.  shuffle=True
1.  initial_epoch=0


