# Core Concepts
## Q1 : Introduction To System Design ?
### The Problem If We Don't Know System Design 
-- Socho Tum na Ek Photo Sharing App Bnaya.
-- User Us App pr 
    - Sign kr skta ha
    - Uploade photo kr skta ha
    - Follow Kr Skta ha
    - Scroll Kr Skta ha
-- Tum ne Application ka Code Code Likha
-- Sab Infomation Ek Single Server pr Deploy kri And Sab Pefectly Chla
-- In Fact , Ek Server Enough hota ha To handle 1000 user And Store their information Like Photos , data.

![alt text](/System_Design/AlgoMasterTuts/Photos/image.png)

-- Now Imagine Kro Million of people Tumra app use krta ha shuru kr de.
-- Tumra Photo Upload krna ka Code tho same hi rehna wala ha , But ab ek asa Problem Tum ko solve krna ha Jo Bilkul hi alag ha ek type se.
-- Problems Like
    - Storage : Millions of user ka data kha store kra jaya ga.
    - Failures : Kya hoga Agar Tum Server hi Crash ho Jaya.
    - Distance : Tum tumra application ka Feed india ke users ka liya fast kasa kro ge jab ki tumra application server hi U.S.A pe ha.
    - Spikes : Imagine Kro ek popular Creater ne photo post kra  aur million of user ek hi time us ko like ya view krna ki koshish kra.
-- These Types Of Problems are No Longer Solved using code or inside Some Funcation.
-- They depend on how the entire system is designed and how its different parts work together.