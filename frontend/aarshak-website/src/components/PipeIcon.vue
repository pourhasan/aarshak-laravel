<script setup lang="ts">
defineProps<{
    type:
        | "elbow"
        | "tee"
        | "reducer"
        | "coupling"
        | "flange"
        | "branch"
        | "cross"
        | "cap"
        | "union"
        | "nipple"
        | "adapter"
        | "valve"
        | "socket"
        | "endcap"
        | "bend"
        | "pvc-cement"
        | "adhesive"
        | "pipe-clamp"
        | "pipe-clip";
}>();
</script>

<template>
    <svg
        viewBox="0 0 64 64"
        fill="none"
        xmlns="http://www.w3.org/2000/svg"
        class="size-8 shrink-0 text-black dark:text-white"
        stroke="currentColor"
        stroke-width="2.7"
        stroke-linecap="round"
        stroke-linejoin="round"
    >
        <!-- 01 Elbow -->&#xA;        <g v-if="type === 'elbow'">
        <path d="M14 10V31C14 41 21 48 31 48H52" />
        <path d="M25 10V29C25 33 28 36 32 36H52" />
        <path d="M14 10C14 5 25 5 25 10" />
        <path d="M14 10C14 15 25 15 25 10" />
        <path d="M52 36C59 36 59 48 52 48" />
        <path d="M14 31C14 41 21 48 31 48" />
    </g>

        <!-- 02 Tee -->&#xA;        <g v-else-if="type === 'tee'">
        <path d="M12 35H52M12 45H52" />
        <path d="M25 35V12M37 35V12" />
        <ellipse cx="31" cy="12" rx="6" ry="3" />
        <path d="M12 35C5 35 5 45 12 45" />
        <path d="M52 35C59 35 59 45 52 45" />
        <path d="M25 12C25 8 37 8 37 12" />
    </g>

        <!-- 03 Reducer -->&#xA;        <g v-else-if="type === 'reducer'">
        <path d="M9 17L23 17L48 27L56 27" />
        <path d="M9 43L23 43L48 33L56 33" />
        <path d="M9 17V43M56 27V33" />
        <path d="M14 17V43M52 27V33" />
        <path d="M23 17C23 23 23 37 23 43" />
    </g>

        <!-- 04 Coupling -->&#xA;        <g v-else-if="type === 'coupling'">
        <path d="M9 22L55 22M9 42L55 42" />
        <path d="M18 15V49M46 15V49" />
        <path d="M18 15L46 15M18 49L46 49" />
        <path d="M9 22C4 22 4 42 9 42" />
        <path d="M55 22C60 22 60 42 55 42" />
        <path d="M23 22V42M41 22V42" />
    </g>

        <!-- 05 Flange -->&#xA;        <g v-else-if="type === 'flange'">
        <path d="M24 12V28M40 12V28" />
        <ellipse cx="32" cy="12" rx="8" ry="4" />
        <ellipse cx="32" cy="12" rx="5" ry="2.5" />
        <path d="M12 28V42M52 28V42" />
        <path d="M24 28V42M40 28V42" />
        <ellipse cx="32" cy="28" rx="20" ry="7" />
        <ellipse cx="32" cy="42" rx="20" ry="7" />
        <ellipse cx="32" cy="42" rx="8" ry="3" />
        <circle cx="17" cy="29" r="1.8" />
        <circle cx="47" cy="29" r="1.8" />
        <circle cx="17" cy="42" r="1.8" />
        <circle cx="47" cy="42" r="1.8" />
    </g>

        <!-- 06 Y Branch -->&#xA;        <g v-else-if="type === 'branch'">
        <path d="M29 45L13 20M35 45L51 20" />
        <path d="M29 45V55M35 45V55" />
        <path d="M13 20L19 14M51 20L45 14" />
        <ellipse cx="15" cy="17" rx="5" ry="3" transform="rotate(-55 15 17)" />
        <ellipse cx="49" cy="17" rx="5" ry="3" transform="rotate(55 49 17)" />
        <path d="M29 45C29 50 35 50 35 45" />
        <path d="M29 55C29 60 35 60 35 55" />
    </g>

        <!-- 07 Cross -->&#xA;        <g v-else-if="type === 'cross'">
        <path d="M10 27H54M10 37H54" />
        <path d="M27 10V54M37 10V54" />
        <ellipse cx="32" cy="10" rx="5" ry="3" />
        <ellipse cx="32" cy="54" rx="5" ry="3" />
        <path d="M10 27C5 27 5 37 10 37" />
        <path d="M54 27C59 27 59 37 54 37" />
    </g>

        <!-- 08 Cap -->&#xA;        <g v-else-if="type === 'cap'">
        <path d="M19 23V38C19 46 45 46 45 38V23" />
        <ellipse cx="32" cy="23" rx="13" ry="6" />
        <path d="M19 38C19 46 45 46 45 38" />
        <path d="M24 17V12M40 17V12" />
        <path d="M24 12H40" />
    </g>

        <!-- 09 Union -->&#xA;        <g v-else-if="type === 'union'">
        <path d="M7 24H57M7 40H57" />
        <path d="M18 17V47M46 17V47" />
        <path d="M18 17L46 17M18 47L46 47" />
        <path d="M25 17L28 11H36L39 17" />
        <path d="M25 47L28 53H36L39 47" />
        <path d="M7 24C2 24 2 40 7 40" />
        <path d="M57 24C62 24 62 40 57 40" />
    </g>

        <!-- 10 Nipple -->&#xA;        <g v-else-if="type === 'nipple'">
        <path d="M12 23H52M12 39H52" />
        <path d="M12 23V39M52 23V39" />
        <path d="M17 23V39M22 23V39M27 23V39M32 23V39M37 23V39M42 23V39M47 23V39" />
        <ellipse cx="12" cy="31" rx="4" ry="8" />
        <ellipse cx="52" cy="31" rx="4" ry="8" />
    </g>

        <!-- 11 Adapter -->&#xA;        <g v-else-if="type === 'adapter'">
        <path d="M12 20H31L48 27V37L31 44H12Z" />
        <path d="M12 20V44M48 27V37" />
        <path d="M17 20V44M43 29V35" />
        <path d="M31 20V44" />
    </g>

        <!-- 12 Valve -->&#xA;        <g v-else-if="type === 'valve'">
        <path d="M5 29H20M44 29H59M5 39H20M44 39H59" />
        <path d="M20 25L32 34L20 43Z" />
        <path d="M44 25L32 34L44 43Z" />
        <path d="M32 25V15M23 15H41" />
        <path d="M27 11H37" />
    </g>

        <!-- 13 Socket -->&#xA;        <g v-else-if="type === 'socket'">
        <path d="M10 22H54M10 42H54" />
        <path d="M19 15V49M45 15V49" />
        <path d="M19 15H45M19 49H45" />
        <path d="M10 22C5 22 5 42 10 42" />
        <path d="M54 22C59 22 59 42 54 42" />
        <path d="M25 22V42M39 22V42" />
    </g>

        <!-- 14 End Cap -->&#xA;        <g v-else-if="type === 'endcap'">
        <path d="M17 19V39C17 47 47 47 47 39V19" />
        <ellipse cx="32" cy="19" rx="15" ry="7" />
        <path d="M17 39C17 47 47 47 47 39" />
        <path d="M47 19C55 19 55 39 47 39" />
        <path d="M22 19C22 24 42 24 42 19" />
    </g>

        <!-- 15 Bend -->&#xA;        <g v-else-if="type === 'bend'">
        <path d="M12 12V30C12 42 22 50 34 50H52" />
        <path d="M22 12V29C22 36 27 40 34 40H52" />
        <path d="M12 12C12 7 22 7 22 12" />
        <path d="M52 40C58 40 58 50 52 50" />
        <path d="M12 30C12 42 22 50 34 50" />
    </g>

        <!-- 16 PVC Cement Can -->&#xA;        <g v-else-if="type === 'pvc-cement'">
        <path d="M17 19H47V48C47 53 17 53 17 48Z" />
        <path d="M17 19C17 15 47 15 47 19" />
        <path d="M17 48C17 53 47 53 47 48" />
        <path d="M23 19V12H41V19" />
        <path d="M23 12C23 9 41 9 41 12" />
        <path d="M23 29H41V42H23Z" />
        <path d="M27 34H37M27 38H37" />
    </g>

        <!-- 17 Adhesive Bottle -->&#xA;        <g v-else-if="type === 'adhesive'">
        <path d="M23 19H41V25L46 31V49C46 54 18 54 18 49V31L23 25Z" />
        <path d="M23 19V12H41V19" />
        <path d="M27 12V7H37V12" />
        <path d="M18 31C18 35 46 35 46 31" />
        <path d="M24 39H40M24 43H40" />
    </g>

        <!-- 18 Pipe Clamp -->&#xA;        <g v-else-if="type === 'pipe-clamp'">
        <ellipse cx="32" cy="27" rx="21" ry="10" />
        <ellipse cx="32" cy="27" rx="15" ry="6" />
        <path d="M11 27V35C11 41 53 41 53 35V27" />
        <path d="M18 36V46M46 36V46" />
        <path d="M14 46H22M42 46H50" />
        <circle cx="18" cy="46" r="2" />
        <circle cx="46" cy="46" r="2" />
    </g>

        <!-- 19 Pipe Clip -->&#xA;        <g v-else-if="type === 'pipe-clip'">
        <path d="M13 38C13 13 51 13 51 38" />
        <path d="M19 38C19 21 45 21 45 38" />
        <path d="M13 38V46M51 38V46" />
        <path d="M13 46H23M41 46H51" />
        <path d="M23 46V51M41 46V51" />
        <path d="M23 51H41" />
        <circle cx="18" cy="46" r="2" />
        <circle cx="46" cy="46" r="2" />
    </g>
    </svg>
</template>
