# Important points:
* After try catch and finally the following code will only be executed if there is a catch block, eg. if there is only try and finally the following lines after finally will not be executed.
* If there are try inside try and try and finally inside a finally and there are multiple return statements inside them. Then the method will return the last returned value
* There can be throw statements inside try, catch or even in finally blocks
