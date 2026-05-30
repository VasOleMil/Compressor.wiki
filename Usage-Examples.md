# [Coordination number](https://en.wikipedia.org/w/index.php?curid=1349361309) thermodinamical accesibility # 

Packing with elastic procedures allows to estimate accessibility of state, for hyperspaces inclusively.

|D|-2|-1|KN|+1|+2|
|---|---|---|---|---|---|
|4D|23|24|25|26|27| 
|P|*|*|*|0|0| 

Testing procedures:

```c
//--------------------------------------------------------------------
//"CompTest.h" example
#ifndef COMPTEST_HTSCAN
#define COMPTEST_HTSCAN

#ifdef __cplusplus
extern "C" {
#endif
//- - - - - - - - - - - - - - -
extern void CompTestStep(void);
//- - - - - - - - - - - - - - -
#ifdef __cplusplus
}
#endif
#endif//COMPTEST_HTSCAN
//--------------------------------------------------------------------
//"CompTest.c" example
#include"CompTest.h"
#include"СComp.h"
#include <time.h>
#include <stdio.h>
#include <stdlib.h>
#include <windows.h>
void
CompTestStep()
{
	
	int Strt, Send, sn, Sser, sr, cs;

	double Tsec, Gspd; clock_t str_t, end_t;
	
	Strt = 23;    //start candidate 
	Send = 27;    //end candidate
	Sser = 2000;  //seria number per coordination number
	Gspd = 1e-3;  //growing speed

	CompInit(4);  //dimension

	sn = Strt;	while (sn <= Send)
	{		
		sr = 1; while (sr <= Sser)
		{
			srand(sr + GetTickCount());

			SortAdd(1, sn, 1.0, 0.0);

			CompLoad(1.0, 0.0, Gspd);	

			str_t = clock();
			
			while (Sc < Sn) CompStep(); //main loop
		
			end_t = clock(); cs = (Cb + Ce);

			Tsec = (double)(end_t - str_t) / CLOCKS_PER_SEC;

			GetVolume(); SortDel(1);

			printf("\n\nElapsed time: %.0f s", Tsec);
			printf("\nTotal steps: %ld", cs);
			printf("\nproductivity: %.0f", (double)cs / Tsec);
			printf("\n--------------\n");
			sr++; //repeat till seria number reached
		}	sn++; //next coordination number candidate
	}

	CompFree();
	
	return;
}
//--------------------------------------------------------------------
//Add to CMode.h & CComp.h
extern void GetVolume(void);//output coordinates to console
//--------------------------------------------------------------------
//Add to CMode.c 
void
GetVolume(void)
{
    long rm = Rn - 1; double Rt = (Si = Sv->Vc->v)->Rt, Rr;

    char fs[6]; sprintf(fs, "%%.%lde", Fm);  Rr = Rb / Rt;

    Ex = Et = Ev->Vc;               //filters
    do 
    {
        Ei = Et->v; Xi = Ei->X;     //no out print
        for (k = 0; k < Rn; k++)    //mark out state
            if (fabs(Xi[k]) >= Rb)  { printf("\n<0"); return; }
    } while ((Et = Et->n) != Ex);

    printf("\nkT = "); printf(fs, kT);
    printf("\nGc = "); printf(fs, Gc);
    printf("\nDe = "); printf(fs, De);
    printf("\nCb = "); printf("%ld", Cb);
    printf("\nCe = "); printf("%ld", Ce);
    printf("\nRn = "); printf("%ld", Rn);
    printf("\nBn = "); printf("%ld", Bn);
    printf("\nRb = "); printf(fs, Rb);
    printf("\nRt = "); printf(fs, Rt);
    printf("\n\nRb/Rt = "); printf(fs, Rr);
                                    //no coordinate print on rare
    if (Rr > 3.01)                  { printf("\n>3"); return; }
      
    Ex = Et = Ev->Vc; printf("\n"); //output selected coordinates 
    do
    {
        Ei = Et->v; Xi = Ei->X;    printf("\n{");
        for (k = 0; k < rm; k++) { printf(fs, Xi[k]); printf(", "); };
        printf(fs, Xi[rm]);      printf("}%c", (Et->n == Ex)?' ':',');
    } while ((Et = Et->n) != Ex);
   
}//output params and array to console
//--------------------------------------------------------------------

```
