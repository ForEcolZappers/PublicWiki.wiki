# Servers

## Jasmin

### What is Jasmin?

The JASMIN facility is a "super-data-cluster" which delivers infrastructure for data analysis. It is available to NERC funded researchers. Non-NERC funded access applications may be possible, subject to available capacity.

### Getting started on Jasmin:

1. Start opening a Jasmin account [here](https://accounts.jasmin.ac.uk/)
2. Create an ssh key following steps [here](https://help.jasmin.ac.uk/article/185-generate-ssh-key-pair) (PS: they suggest to use Mobaxtrem to do it, I highly recommend using the Ubuntu app instead if you have windows 10)
3. Now you can finish your Jasmin registration by putting the ssh key when asked.
4. Go to your Jasmin account services and  request [Login Services](https://help.jasmin.ac.uk/article/161-get-login-account)
5. Request access to `forecol` in Group Workspaces
6. Request access to `nerctools` in Additional services (if you are NERC funded)
7. Set-up bbcp for datatransfer because it's the easiest: to do go to your ubuntu shell and install git, and do `git clone http://www.slac.stanford.edu/~abh/bbcp/bbcp.git`
8. Follow these [instructions](https://help.jasmin.ac.uk/article/3824-data-transfer-tools-bbcp)  if you want to load or download data from Jasmin
9. To submit a job to a queue follow these [instructions](https://help.jasmin.ac.uk/article/113-submit-jobs)
In short you have to start with bsub -q test (each queue has a limited time access to a number of servers, when you first request access you’re usually given access to the test queue in which you can test your scripts - check queue info [here] (https://help.jasmin.ac.uk/article/274-lotus-queues) )
To check the status of your job: `bjobs`

### Group workspace `forecol`

Once you have access to the group workspace you will be able to access it at `/gws/nopw/j04/forecol`


## Cambridge Service for Data-Driven Discovery (CSD3)

[The Uni cluster](https://www.hpc.cam.ac.uk/high-performance-computing)

## Plant Sciences (Hydrogen) cluster

Request access from [Plant Sciences Computing](mailto:computing@plantsci.cam.ac.uk)

[Cluster FAQ](https://wiki.cam.ac.uk/plantsci-bioinfo/Cluster_FAQ)
