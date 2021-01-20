### Adding and removing cards

The *Experiment Overview* page gives you insight into who the latest experiment is performing. Depending on your experiment, you may want to ad or remove cards from the page. 

In the `config.ini` file, which can be edited on the *Edit Config.ini* page, you'll find sections labelled `ui.overview.*`. Entries under these sections can be toggled on and off (`1` for on, `0` for off). 
 
[[https://user-images.githubusercontent.com/884032/103485996-909df100-4dc8-11eb-9fee-a9b6d6fb19b1.png|width=650px]]

### Relabel Pioreactors temporarily

The Pioreactor has a permanent name (provided by the RaspberryPi), but you may want to relabel Pioreactors on the overview to make it easier to analyze and understand your experiments. You can choose to relabel all, none, or a subset of Pioreactors under the `ui.overview.rename` section in the `config.ini` file, which can be edited on the *Edit Config.ini* page. The new labels will show up in the *Experiment Overview* and *Pioreactors* page. They will **not** be relabelled in the exported data, however. 

[[https://user-images.githubusercontent.com/884032/103486122-5b45d300-4dc9-11eb-89c4-bcff446fb98a.png|width=600px]]

[[https://user-images.githubusercontent.com/884032/103486145-98aa6080-4dc9-11eb-84c4-5f44d8b2d946.png|width=750px]]