**Last Update: 2016-10-27 +0**

# History of react-native-webrtc

### revision format:

`${branch_name} stable (${branched_from_revision})(+${Cherry-Picks-Num}-${Last-Cherry-Picks-Revision})`

* the webrtc revision in brackets is extracting frrom `Cr-Branched-From` instead `Cr-Commit-Position`  
* the number follows with `+` is the additional amount of cherry-picks since `Branched-From` revision.

### note:
the order of commit revision is nothing to do with the order of cherry-picks, for example, the esarlier committed `cherry-pick-#2` may have higher revision than `cherry-pick-#3` and vice versa.

| react-native-webrtc | WebRTC(ios) | WebRTC(android)  | npm published | note |
| :-------------: | :-------------:| :-----: | :-----: | :-----: | :-----: |
| <= 0.9.0 | revision 11177 ~47               | revision 11139 ~47                    | :heavy_check_mark: | |
| 0.10.0 | 52 stable<br>(12798)<br>(+10-13039)<br>32/64 | 52 stable<br>(12798)<br>(+10-13039)<br>32/64 | :heavy_check_mark: | git-lfs |
| 0.11.0 | 52 stable<br>(12798)<br>(+10-13039)<br>32/64 | 52 stable<br>(12798)<br>(+10-13039)<br>32/64 | :heavy_check_mark: | git-lfs |
| 0.12.0 | 53 stable<br>(13317)<br>(+6-13855)<br>32/64 | 53 stable<br>(13317)<br>(+6-13855)<br>32/64 | :heavy_check_mark: | git-lfs |
| 0.13.0 | 53 stable<br>(13317)<br>(+6-13855)<br>32/64 | 53 stable<br>(13317)<br>(+6-13855)<br>32 | :heavy_check_mark: | |
| 0.53.1 | 53 stable<br>(13317)<br>(+6-13855)<br>32/64 | 53 stable<br>(13317)<br>(+6-13855)<br>32 | :heavy_check_mark: | |
| 0.53.2 | 53 stable<br>(13317)<br>(+6-13855)<br>32/64 | 53 stable<br>(13317)<br>(+6-13855)<br>32 | :heavy_check_mark: | |
| master | 53 stable<br>(13317)<br>(+6-13855)<br>32/64 | 53 stable<br>(13317)<br>(+6-13855)<br>32 | :warning:          | |


# webrtc version

The webrtc library of this repository is based on [webrtc-build-script](https://github.com/pristineio/webrtc-build-scripts) opensourced and maintained by [pristine](http://tech.pristine.io/) and it seems pristine is no longer maintain the [auto-build](http://tech.pristine.io/automated-webrtc-building/) but [webrtc-build-script](https://github.com/pristineio/webrtc-build-scripts)

## WebRTC Library git revision build Info

**webRTC git branch mapping revision:**

[wertc git repo](https://chromium.googlesource.com/external/webrtc)  
[chrome release history wiki](https://en.wikipedia.org/wiki/Google_Chrome_release_history)  


45 -> 9565  
46 -> 9745  
47 -> 10155  
48 -> 10622  
49 -> 11252  
50 -> 11765  
51 -> 12279  
52 -> 12798  
53 -> 13317 (+6 cherry-picks 13855)
54 -> 13869 (+6 cherry-picks 14091) (Stable)