```
 2293  git commit --allow-empty -m "first commit"\n
 2294  git push origin main
 2295* ghq get https://github.com/kokoichi206/private-files.git
 2296* cd ghq/github.com/kokoichi206
 2297* ls
 2298* code private-files
 2299* ls
 2300* cd private-files
 2301* ls
 2302* git add .
 2303* git branch -m master main
 2304* git push -u origin main\n\n
 2305* git push origin main\n\n
 2306* git commit -m 'e'
 2307* git push origin main\n\n
 2308* git add .
 2309* git commit -m 'add aab key'
 2310* git push
 2311  ls
 2312  cd app
 2313  ls
 2314  base64 ./app/release.keystore
 2315  cd ..
 2316  base64 ./app/release.keystore
 2317  ls
 2318  git push -f
 2319  ghq get https://github.com/linux-command-android-app/docs.git
 2320  ls
 2321  cd ..
 2322  ls
 2323  cd docs
 2324  ls
 2325  git branch -m master main
 2326  git push origin main
 2327  git push -u origin main
 2328  git commit --allow-empty -m "first commit"\n
 2329  git push -u origin main
 2330  ls
 2331  git branch --set-upstream-to=origin/gh-pages master
 2332  git branch --set-upstream-to=origin/gh-pages main
 2333  git fetch
 2334  git branch --set-upstream-to=origin/gh-pages main
 2335  git checkout gh-pages
 2336  git pull
 2337  git push
 2338  git checkout main
 2339  git pull
 2340  git merge gh-pages
 2341  code .
 2342  git merge --allow-unrelated-histories gh-pages
 2343  git push
 2344  git push origin HEAD
 2345  ls
 2346  cd ..
 2347  ls
 2348  rm -rf docs
 2349  ghq get https://github.com/linux-command-android-app/docs.git
 2350  code docs
 2351  git checkout gh-pages
 2352  cd docs
 2353  git checkout gh-pages
 2354  ls
 2355  git add .
 2356  git commit -m '初期設定'
 2357  git push origin main
 2358  git checkout gh-pages
 2359  ls
 2360  cd ..
 2361  cd docs
 2362  git checkout main
 2363  bash scripts/merge_main_to_gh.sh
 2364  git merge --abort
 2365  git reset -merge
 2366  git reset --merge
 2367  git reset --rebase
 2368  git rebase --abort
 2369  git checkout main
 2370  git checkout gh-pages
 2371  git checkout main
 2372  bash scripts/merge_main_to_gh.sh
 2373  git rebase --abort
 2374  git push
 2375  git pull
 2376  git add ,.
 2377  git add .
 2378  git commit -m 'tmp'
 2379  git checkout main
 2380  bash scripts/merge_main_to_gh.sh
 2381  git add .
 2382  git commit -m 'resolve rebase conflict'
 2383  git rebase --continue
 2384  ls
 2385  git checkout main
 2386  ls
 2387  bash scripts/merge_main_to_gh.sh
 2388  git checkout gh-pages
 2389  git push -f
 2390  git checkout main
 2391  bash scripts/merge_main_to_gh.sh
 2392  git add .
 2393  git commit -m '初期設定'
 2394  bash scripts/merge_main_to_gh.sh
 2395  ls
 2396  bash scripts/merge_main_to_gh.sh
 2397  git push -f
 2398  cd ..
 2399  ls
 2400  ghq get https://github.com/linux-command-android-app/testete.git
 2401  git checkout gh-pages
 2402  cd testete
 2403  git checkout gh-pages
 2404  vim README.md
 2405  git add .
 2406  git commit -m 'af'
 2407  git push
 2408  ls -la
 2409  cat index.md
 2410  vim README.md
 2411  cat README.md
 2412  git add .
 2413  git commit -m 'ea'
 2414  git push
 2415  ls -la
 2416  ls
 2417  cd ..
 2418  ls
 2419  mv docs/README.md .
 2420  ls
 2421  mv docs/scripts/merge_main_to_gh.sh .
 2422  ls
 2423  mv docs/index.md .
 2424  rm rf docs
 2425  code .
 2426  ls
 2427  ghq get https://github.com/linux-command-android-app/docs.git
 2428  ls
 2429  rm -rf docs
 2430  ls
 2431  ghq get https://github.com/linux-command-android-app/docs.git
 2432  code docs
 2433  cd docs
 2434  git checkout gh-pages
 2435  git add .
 2436  git commit -m '初期設定'
 2437  bash scripts/merge_main_to_gh.sh
 2438  ls
 2439  bash scripts/merge_gh_to_main.sh
 2440  git rebase --continue
 2441  git add .
 2442  git status
 2443  git commit -m 're'
 2444  git rebase --continue
 2445  ls
 2446  git checkout gh-pages
 2447  git history
```