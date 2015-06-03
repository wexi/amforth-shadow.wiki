Welcome to the AmForth-Shadow wiki!
===================================

AmForth master site is NO LONGER http://amforth.sourceforge.net/
----------------------------------------------------------------

10/30/2014 Bad News:

[The Shadow May Have To Disengage From Its Body](https://github.com/wexi/amforth-shadow/wiki/AmForth-HQ-license-change-from-GPLv2-to-GPLv3)
:-(

Thanks, Enoch.

Moving on
---------

AmForth-Shadow development continues and we are interested in peer
review. However, on the amforth-devel mailing list we seem to have become
"persona non grata" :angry: So, in the alternative let's try this wiki to
draw attention to our work.

* 05/30/2015 censored submission:
  
  All:
	
	The Forth 200x Committee already recognizes the importance of
    locals. Wouldn't it be nice to have something similar in AmForth? Sure,
    but that's hard work.

	AmForth-Shadow now offers a simple alternative which, is expected,
	would cover the majority of cases. The code is free to copy (under a
	FreeBSD like license):
	[link](https://github.com/wexi/amforth-shadow/blob/master/core/words/greek.asm)

	Enjoy, Regards, Enoch.

	**A lazy man locals implementation (aka three Greek locals)**

	words/greek.asm uses the AVR VM otherwise unused registers ah:al
	(r7:r6) “α”, bh:bl (r9:r8) “β” and ch:cl (r11:r10) “γ” to create three
	Forth Greek alphabet named fast locals.  Here is an example where “(3)”
	is responsible for initializing the locals from the stack. Use “(2)” or
	“(1)” if your word is using two locals (“α” “β”) or just one (“α”).

~~~~
	: test1 (3)  α . β . γ .  ;
	: test2 (3)  α . β . γ . α 1+ β 1+ γ 1+ test1 α . β . γ .  ;
	> 1 2 3 test2 
	1 2 3 2 3 4 1 2 3  ok
~~~~
	: sort  ( α=addr β=length γ=order -- ) (3) your-favorite-sort-algorithm ;

	Note: AmForth-Shadow supports UTF-8 dictionary names.
