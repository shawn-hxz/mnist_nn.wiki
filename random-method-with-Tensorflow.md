`````random中　seed stddev　的意义

from tensorflow.python.framework import dtypes
from tensorflow.python.framework import random_seed

     seed1,seed2 = random_seed.get_seed(seed)
     numpy.random.seed(seed 1 if seed is None else seed2)

   　dtype = dtypes.as_dtype(dtype).base_dtype
    if dtype not in (dtypes.uint8, dtypes.float32):
      raise TypeError('Invalid image dtype %r, expected uint8 or float32' % dtype)
    if fake_data:
      self._num_examples = 10000
      self.one_hot = one_hot
    else:
      assert images.shape[0] == labels.shape[0], (
          'images.shape: %s labels.shape: %s' % (images.shape, labels.shape))
      self._num_examples = images.shape[0]## ## ## 
`````

