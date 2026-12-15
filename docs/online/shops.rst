.. _online_shops_section:

Shops: charts, avatars and titles
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Prime 2, XX and Phoenix keep the player's PP (the game's own points, earned at
the end of every stage) in the profile. The :ref:`Profile manager
<online_web_section>` lets you spend them on three kinds of things:

- **Chart shop** (Prime 2): charts the game keeps locked.
- **Avatar shop** (XX and Phoenix): avatars.
- **Title shop** (XX and Phoenix): titles that no play on the cabinet can earn.

Everything is bought on the web page of the game, from your phone, with the
same wallet. Nothing is bought inside the game, and no operator key is needed:
you spend your own PP.

The wallet
----------

The wallet is the PP you **earned minus the PP you spent** in the three shops.
No PP is made up: a profile that never played has 0. The game shows the wallet
as its PP.

A purchase is refused when:

- you do not have enough PP;
- you already own the item;
- the item is free, or is not for sale;
- the profile is **playing on the cabinet right now** (logged in on a side of
  the running game). The game reads the chart list, the avatar, the title and
  the PP only at login: finish the credit, then buy.

What you bought is kept in the profile folder (on your stick, in ``ntdec/``, or
on the machine), in ``shop.json`` (charts), ``avatars.json`` and
``titleshop.json``. Deleting a file gives the PP back and takes the items away.
The files are not signed: the shops are not a protection against editing your
own stick.

Chart shop (Prime 2)
--------------------

Prime 2 keeps **112 charts** (levels 15 to 26, single and double, 54 songs)
locked until they are unlocked on the original online service. On the
machine they are sold on the game page of Prime 2, tab **Chart shop**: every
locked chart with its banner, level, price and *Buy*, with filters for single,
double and owned.

- A bought chart opens **at your next login**, for you only. Guests and other
  players still see it locked.
- A credit with two players opens the chart on the wheel for both sides if
  either side owns it.
- The price depends on the level: 160 PP at level 15, 340 at level 18, 640 at
  level 23, 820 at level 26 (co-op charts 300). An arcade stage at level 23
  with an A gives about 74 PP, so a chart costs a few credits.
- Charts that every card login opens (AM.PASS charts) are not sold.

**XX has no chart shop.** The XX version on the machine opens every chart
itself, so there is nothing to sell.

Avatar shop (XX and Phoenix)
----------------------------

Tab **Avatar shop** of the game page: every avatar with its picture, price and
*Buy* / *Use* / *In use*, with filters all, locked, owned and affordable. The
avatar picker of *My Page* offers **only avatars you own**, and the game is
never sent one you do not own.

- Free: XX avatar 69 (the grey silhouette); Phoenix Azura and Researcher. Every
  profile starts with the free default; there are no random avatars.
- XX prices follow the matching Phoenix avatar, about twenty times higher
  (XX PP are about twenty times the Phoenix PP). Phoenix prices run from 10 to
  800 PP.
- Prime and Prime 2 avatars stay free.

The XX titles **AVATAR COLLECTOR Lv.1 to Lv.5** are earned by owning 5, 10, 25,
50 and 80 bought avatars (the free one does not count).

Title shop (XX and Phoenix)
---------------------------

Titles come from playing (:ref:`online_titles_section`). A few have no
condition that a cabinet can check: staff and event titles, places in
tournaments or global rankings, and some whose condition is not known. These
are **sold** in tab **Title shop**:

.. list-table::
   :header-rows: 1
   :widths: 20 20 60

   * - Game
     - Price
     - Titles sold
   * - XX
     - 200,000 PP
     - 47 titles: tournament and ranking places, boss breaker leaderboard
       places, Prime 2 specialist and VIP, and titles with no known condition
   * - Phoenix
     - 10,000 PP
     - 10 titles: the staff titles (PIU STEPMAKER to PIU STAFF), B1G ONE 2024
       and the 2025 challenger titles

The price is that of the game's own SCROOGE title. A title that can be earned
by playing is never sold. There are no puzzles or hidden challenges: every
title of both games can be had, by playing or by buying.

A bought title is **earned at your next login** like any other: the game shows
its *new title* splash and you may wear it from the page. Buying lowers the
wallet, so it can delay SCROOGE (it asks for the PP in the wallet).

.. _online_titles_section:

How titles are earned
---------------------

Neither game keeps a list of the titles you own, so the **machine's game
server** decides: after every stage it checks the score against the rule of
each title and keeps the ones you earned in your profile. Only earned titles
can be worn, and the web page refuses to set any other.

- **A failed stage does not count**, nor a stage where the life bar broke. The
  rules that say "clear" or "grade" need a passed stage. Titles that count plays (followers, member
  levels) count every play.
- Titles are counted **from the moment the rules were installed**: older
  records of the profile keep no judgements or step makers, so they cannot be
  counted.
- Phoenix: followers (step maker), skill levels, level ratings, boss breakers,
  GAMER (by plate), GOLD to VVIP member (stages played), LOVERS (co-op plays),
  SCROOGE and the one-play feats are checked. The conditions come from the
  title page of the game and its fan wiki.
- XX: followers (by step maker and by artist), grade streaks, totals of
  judgements, difficulty titles and collectors are checked. These conditions come from the
  fan wiki of the early XX versions, so some may differ from the 2.08 game.
- The page lists what each title asks for. Rules the machine cannot check are
  not in the list: those titles are in the Title shop.

Some of the one-play rules of Phoenix:

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Title
     - Condition
   * - Phoenix 193 DOGE MAJOR STOCKHOLDER
     - Clear Waltz of Doge D20 with a Max Combo of exactly 888.
   * - Phoenix 194 B.P.M FOLLOWER
     - Clear Beethoven Virus D18 with the exact judgements the title page
       shows.
   * - Phoenix 197 Human metronome
     - Clear Yeo rae a S1 with 180,000 points or less (the stage must be
       cleared).
   * - Phoenix 198 Perfect breaker
     - Clear Gargoyle - FULL SONG S21 with 444,444 points or less (cleared).
   * - Phoenix 199 CHEATER
     - SG (Superb Game) or better on a chart of level 27 or more, in any mode.
   * - Phoenix 200 SCROOGE
     - 10,000 PP in the wallet.

The *new title* splash
----------------------

When a title is earned, the game shows its *NEW TITLE* picture. The game
decides when it can draw it:

**XX**
  Only at the **end of the credit** (the screen that saves the data). All the
  titles earned in the credit are shown one after the other, six at a time.

**Phoenix**
  Only on the **last PLAY RESULT of the credit**. The machine sends up to eight
  titles after each stage, the game queues them and draws all of them, one
  after the other, on that last result screen. None is lost; a credit that
  earns many titles (for example the first login of a profile that already
  qualifies) takes a few seconds longer.

A title earned or bought at login is shown after the first stage (Phoenix) or
at the end of the credit (XX). Guests earn nothing.
