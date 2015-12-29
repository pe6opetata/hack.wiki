import java.io.*;
import java.util.*;

public class Solution {
    
    private static ArrayList<Integer[]> solutions = new ArrayList<Integer[]>(); 
    public static void main(String[] args) {
        Scanner stdIn = new Scanner(System.in);
        int target = stdIn.nextInt();
        int numbCoins = stdIn.nextInt();
        int[] coins = new int[numbCoins];
        
        for(int i = 0; i < numbCoins; i++) {
            coins[i] = stdIn.nextInt();
        }
        
        Arrays.sort(coins);
        int indexCoin = coins.length - 1;
        int maxCoin = coins[indexCoin];
        while(maxCoin > target && indexCoin != -1) {
            maxCoin = coins[--indexCoin];
        }
        if(maxCoin > target) 
            System.out.println(0);
        Integer[] current = new Integer[maxCoin + 1];
        fill(current);
        findSolution(coins, target, current);
        
        System.out.println(solutions.size());
    }
    
    static void fill(Integer[] current) {
        for(int i = 0 ; i < current.length; i ++) {
            current[i] = 0;
        }     
    }
    
    static int sumNow(Integer[] current) {
        int result = 0;
        int size = current.length;
        if(size > 0) 
            for(int i = 0; i < size; i++) {
                result += current[i] * i;
            }
        
        return result;
    }
    
    static boolean isMember(Integer[] current) {
        for(Integer[] arr : solutions) {
            boolean eq = true;
            for(int i = 0; i < arr.length; i++) {
                if(arr[i]!=current[i]){
                    eq = false;
                    break;
                }
            }
            if (eq)
                return eq;
        }
        return false;
    }
    
    static void findSolution(int[] coins, int target, Integer[] current) {
        
        int sum = sumNow(current);
        if(sum == target) {
            if (!isMember(current)) {
                Integer[] copyCurrent = current.clone();
                /*
                for(int now : copyCurrent) {
                    System.out.print(now);
                }
                System.out.println();
                */
                solutions.add(copyCurrent);
            } 
        } else if (sum < target) {
            for(int coin : coins) {
                if(coin < target) {
                    current[coin] += 1;
                    findSolution(coins, target, current);
                    current[coin] -= 1;
                }
            }
        }   
    }
}
